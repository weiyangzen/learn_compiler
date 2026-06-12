# Research: sources/linux/arch/um/drivers/harddog_kern.c

## Purpose
Kernel-facing UML watchdog driver implemented as a misc `/dev/watchdog` device.

## Important APIs/data structures
Core entry points are `harddog_open`, `harddog_release`, `harddog_write`, and `harddog_ioctl`, backed by `harddog_fops` and `harddog_miscdev`.

## Control flow
Open serializes on `harddog_mutex`, refuses concurrent users through `timer_alive`, optionally fetches the mconsole notify socket, then launches the host watchdog helper through `start_watchdog`. Writes and `WDIOC_KEEPALIVE` call `ping_watchdog`; release stops the helper and clears the singleton state.

## Dependencies
Depends on `harddog.h` and, when built with mconsole, on `mconsole_notify_socket()` from `mconsole_kern.c`.

## Integration points
This file turns the helper-based watchdog mechanism into a standard Linux watchdog device inside UML.

## Risks
The driver is intentionally singleton and has mixed mutex/spinlock protection. Changes to locking or helper lifecycle can wedge the device or leak helper processes.

## Test/build signals
Signals are successful registration of `/dev/watchdog`, correct `WDIOC_GETSUPPORT` behavior, and watchdog keepalives reaching the helper.
