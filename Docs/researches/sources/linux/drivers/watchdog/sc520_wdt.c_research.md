# Research: sources/linux/drivers/watchdog/sc520_wdt.c

## Purpose
This legacy miscdevice driver supports the AMD Elan SC520 watchdog timer. The hardware timeout is short, so the driver uses a kernel timer to refresh hardware while userspace heartbeats arrive within a longer configured software timeout.

## Important APIs/Data Structures
- `wdtmrctl` maps the MMCR watchdog timer control register at `MMCR_BASE + OFFS_WDTMRCTL`.
- Hardware control bits select timeout exponent, reset enable, IRQ flag, and watchdog enable.
- `wdt_config()` performs the required ping, unlock sequence, and one-time configuration write under `wdt_spinlock`.
- `timer` invokes `wdt_timer_ping()` every roughly 250 ms while `next_heartbeat` remains in the future.
- `wdt_fops` implements `/dev/watchdog` operations.

## Control Flow
Module init validates the software timeout, ioremaps the watchdog control register, registers a reboot notifier, and registers the miscdevice. Open enforces single-open, optionally pins module, starts the timer, and configures hardware for reset-enabled watchdog with a roughly 2-second hardware timeout. Timer callback writes the AA/55 ping sequence and requeues while userspace heartbeat is valid. Writes scan for magic `V` and update `next_heartbeat`. Close stops hardware only after magic close; otherwise it keeps the software heartbeat alive and leaves hardware running. Reboot notifier turns hardware off on halt/down.

## Dependencies
- Fixed SC520 MMCR physical address.
- Kernel timers, jiffies, spinlock, and MMIO mapping.
- Miscdevice watchdog ABI and reboot notifier.

## Integration Points
The driver registers `/dev/watchdog` directly and uses an internal timer to bridge userspace heartbeat intervals to a short hardware watchdog. It does not use watchdog core.

## Risks
- Fixed MMCR address means the driver is platform-specific and not dynamically probed.
- Kernel timer latency can matter because hardware timeout is approximately two seconds.
- Unlock/configuration sequences must be preserved exactly.
- On module unload, `nowayout` controls whether the driver turns off hardware before deregistration.

## Test/Build Signals
Build requires MMIO, timers, miscdevice, notifier, and watchdog support. Runtime tests should cover ioremap failure, timer refresh cadence, user heartbeat expiry, magic-close behavior, set-timeout bounds, and reboot notifier disable on SC520 hardware.
