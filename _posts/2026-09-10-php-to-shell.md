---
title: "PHP to Shell: From Upload to RCE (and How to Stop It)"
description: How a PHP web app goes from an innocent file upload or an LFI to remote code execution, what the attack looks like, its impact, and how to detect and prevent it.
author: xFraylin
date: 2026-09-10 10:00:00 -0400
categories: [Techniques, Web]
tags: [rce, webshell, php, defense]
---

> Everything below is for **authorized testing only** — your own labs, CTFs, or
> engagements with written permission. Running this against systems you don't own
> is illegal. I write these notes from the defender's side: understand the attack,
> then kill it.
{: .prompt-warning }

## Overview

"PHP to shell" is the classic path from a web bug to **command execution on the
server**. It almost always comes down to one thing: attacker-controlled input
reaching the PHP interpreter or the operating system. The two most common doors
are an **insecure file upload** and a **Local File Inclusion (LFI)** that can be
turned into code execution.

## How it happens

**1. Insecure upload.** The app lets a user upload a file but trusts the
extension or `Content-Type` instead of validating the real content, and stores it
inside the web root. The canonical minimal web shell is textbook material:

```php
<?php system($_GET['c']); ?>
```

If that lands at `/uploads/avatar.php`, requesting `/uploads/avatar.php?c=id`
runs `id` as the web user. Attackers then usually trade the one-liner for an
interactive reverse shell.

**2. LFI to RCE.** When a parameter like `?page=` is passed straight into
`include()`, an attacker who can get PHP code into *any* readable location (log
poisoning, session files, uploaded data, PHP filter/wrapper chains) turns file
inclusion into execution.

## Impact

Code execution as the web user is rarely the end — it's the foothold. From there
an attacker reads config files and database credentials, pivots to the DB, and
hunts for a privilege-escalation path to `root`. Confidentiality, integrity and
availability of the whole host are on the table.

## Detection & containment

- Watch the upload directory for files with executable extensions (`.php`,
  `.phtml`, `.phar`) and for **double extensions** (`shell.jpg.php`).
- Alert on web-server processes spawning `sh`, `bash`, `nc`, `python`, or
  `whoami` — a web app shelling out is almost never normal.
- Egress-filter outbound connections from web servers so a reverse shell can't
  dial home.
- If you suspect compromise: isolate the host, preserve logs, rotate every
  credential the web user could read.

## Hardening

- Validate uploads by **content**, not extension; store them **outside the web
  root** or on object storage, and serve them through a handler that never
  executes code.
- Disable execution in upload paths (e.g. in Nginx, don't route `*.php` there; in
  Apache, `php_admin_flag engine off`).
- `disable_functions = system,exec,shell_exec,passthru,popen,proc_open` in
  `php.ini` for apps that never need them.
- Never pass user input to `include`/`require`; use an allowlist of known pages.
- Run PHP with least privilege and a read-only web root where possible.

## References

- OWASP — Unrestricted File Upload
- OWASP Testing Guide — Testing for Local File Inclusion
- PHP manual — `disable_functions`
