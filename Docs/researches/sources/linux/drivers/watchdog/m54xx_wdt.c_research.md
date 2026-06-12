# Research: sources/linux/drivers/watchdog/m54xx_wdt.c

## Purpose
Legacy miscdevice watchdog for ColdFire M54xx processors. It uses architecture-specific watchdog registers and exposes the classic `/dev/watchdog` ABI.

## Important APIs/data structures
- Global `wdt_status` tracks in-use and magic-close flags.
- `wdt_enable()`, `wdt_disable()`, and `wdt_keepalive()` perform hardware register sequences.
- File operations implement open, write, ioctl, and release.
- Module parameters: `heartbeat` and `nowayout`.

## Control flow
Module init registers the watchdog miscdevice. Open enforces single-open, enables the watchdog, and pings it. Writes ping when data is present and parse magic close. Ioctls report support/status, keepalive, set/get timeout, and options. Release disables only when magic close is set and nowayout is false; otherwise it leaves hardware running and pings.

## Dependencies
Depends on ColdFire M54xx watchdog register definitions, miscdevice watchdog ABI, user-copy helpers, and module parameters.

## Integration points
Exposes `/dev/watchdog` through `WATCHDOG_MINOR`, not the modern watchdog core. It is integrated at the architecture/platform register level.

## Risks
Legacy manual ABI handling is more error-prone than watchdog core. Timeout programming range depends on hardware register encoding. Unexpected close keeps watchdog active. No platform probe means build/runtime targeting must be architecture-specific.

## Test/build signals
Build on ColdFire M54xx configurations. Runtime tests include miscdevice registration, single-open enforcement, magic close, ioctl timeout handling, and actual reset on missed keepalive.
