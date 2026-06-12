# Research: sources/linux/drivers/watchdog/mixcomwd.c

## Purpose
Legacy ISA-style watchdog driver for MixCom/FlashCom cards. It uses I/O port probing and a kernel timer to continuously ping hardware while userspace maintains `/dev/watchdog`.

## Important APIs/data structures
- Static card table lists candidate ports and card IDs.
- Global state tracks selected `watchdog_port`, open bit, timer alive flag, timer object, and magic-close flag.
- `mixcomwd_ping()` writes to the selected port; `mixcomwd_timerfun()` schedules periodic pings.
- File operations implement open, release, write, and ioctl.

## Control flow
Init probes known ports with `checkcard()`, reserves the selected I/O region, registers the miscdevice, and leaves the watchdog idle. Open enforces single-open, starts periodic timer pings, and marks active. Writes ping and parse magic close. Release stops timer/pings only after magic close unless nowayout is set. Ioctls report fixed capabilities and keepalive. Exit deregisters the miscdevice, stops the timer, and releases I/O ports.

## Dependencies
Depends on ISA I/O ports, miscdevice watchdog ABI, kernel timers, user-copy helpers, and fixed card ID probing.

## Integration points
Exposes legacy `/dev/watchdog` via `WATCHDOG_MINOR`. Hardware detection is by direct I/O probing rather than platform enumeration.

## Risks
I/O probing can be unsafe on non-target hardware if port assumptions are wrong. The timer keeps hardware alive independently of userspace until close/timeout logic decides otherwise. Timeout is fixed by card behavior and not programmable. Legacy misc ABI handling must correctly manage magic close and nowayout.

## Test/build signals
Build on systems with I/O port support. Runtime signals include card ID detection, I/O region reservation, miscdevice registration, periodic ping timer activity, and watchdog reset when pings stop.
