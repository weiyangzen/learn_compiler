# Research: sources/linux/tools/testing/selftests/watchdog/watchdog-test.c

## Purpose
This command-line utility exercises the Linux watchdog character device API. It can query status, boot status, timeout, pretimeout, time-left, support information, enable/disable the watchdog, and optionally keep it alive in a loop.

## Important APIs/Data Structures
It uses `/dev/watchdog` by default, `getopt_long()`, `struct watchdog_info`, and watchdog ioctls such as `WDIOC_GETSUPPORT`, `WDIOC_KEEPALIVE`, `WDIOC_SETOPTIONS`, `WDIOC_GETSTATUS`, `WDIOC_GETBOOTSTATUS`, `WDIOC_SETTIMEOUT`, `WDIOC_GETTIMEOUT`, `WDIOC_SETPRETIMEOUT`, `WDIOC_GETPRETIMEOUT`, `WDIOC_GETTIMELEFT`, and `WDIOC_GETTEMP`.

## Control Flow
The program first parses `-f/--file` to choose a device, opens it write-only, validates it with `WDIOC_GETSUPPORT`, resets option parsing, then processes options left-to-right. One-shot query or failed set operations skip the keepalive loop. Without one-shot options, it registers signal handlers and repeatedly sends `WDIOC_KEEPALIVE` at the configured ping rate.

## Dependencies
It depends on watchdog device nodes, kernel watchdog support, root or sufficient permissions, and `linux/watchdog.h`.

## Integration Points
The Makefile builds this as `watchdog-test`. It integrates with watchdog drivers through standard ioctls and magic-close behavior by writing `V` before close.

## Risks
Misuse can enable a real watchdog and reboot the system if keepalives stop or magic close is unsupported. `SIGKILL` cannot actually be caught despite being registered.

## Test/Build Signals
Output strings report ioctl success/failure and decoded status flags. Open failures identify missing device, permission problems, or non-watchdog files.
