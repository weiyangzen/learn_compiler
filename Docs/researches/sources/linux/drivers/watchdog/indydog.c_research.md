# Research: sources/linux/drivers/watchdog/indydog.c

## Purpose
Legacy miscdevice watchdog for SGI IP22 Indy hardware. It uses SGI machine registers to start, stop, and ping a fixed-timeout hardware watchdog.

## Important APIs/data structures
- Global `indydog_alive` bit enforces single-open semantics.
- `indydog_lock` protects hardware register updates.
- File operations implement open, release, write, and ioctl on `/dev/watchdog`.
- Reboot notifier stops the watchdog on halt or poweroff when allowed.

## Control flow
Module init registers a reboot notifier and a watchdog miscdevice. Open sets the in-use bit and starts the watchdog. Writes ping the watchdog when any data is written. Ioctls expose support, status, keepalive, and fixed timeout reporting. Release stops the watchdog unless nowayout is set, then clears the in-use bit. Exit deregisters the miscdevice and notifier.

## Dependencies
Depends on SGI IP22 hardware headers/register access, miscdevice watchdog ABI, reboot notifier APIs, spinlocks, and user-copy helpers.

## Integration points
Exports the legacy `/dev/watchdog` misc minor rather than `struct watchdog_device`. It is platform-specific to SGI IP22 and integrates with reboot notification for shutdown handling.

## Risks
The timeout is fixed at 30 seconds and not mediated by watchdog core policies. Magic-close semantics are limited compared with newer watchdog-core drivers. Correct locking is needed around machine register access. The driver is not portable beyond the targeted SGI platform.

## Test/build signals
Build only makes sense on SGI/IP22-capable configurations. Runtime validation consists of miscdevice registration, single-open enforcement, ping writes, ioctl timeout/support responses, and watchdog stop on controlled shutdown when nowayout is false.
