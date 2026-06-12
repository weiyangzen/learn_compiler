# Research: sources/linux/drivers/watchdog/sb_wdog.c

## Purpose
This legacy miscdevice driver exposes the second hardware watchdog on SiByte SB1 SoCs. The hardware has a first-expiry interrupt and a second-expiry reset, with a 23-bit microsecond counter.

## Important APIs/Data Structures
- Global `kern_dog` and `user_dog` point to the two watchdog config registers; the driver exposes `user_dog`.
- `sbwdog_set()` writes the initial count and disables/reloads under `sbwd_lock`.
- `sbwdog_pet()` sets the reload/start bit.
- `sbwdog_gate` enforces single open and `expect_close` implements magic close.
- `sbwdog_interrupt()` handles watchdog first-stage interrupts for user and kernel watchdogs.

## Control Flow
Module init registers a reboot notifier, requests IRQ 1 shared for the user watchdog, and registers `/dev/watchdog`. Open enforces single-open, pins the module, programs the initial timeout, and enables the watchdog. Writes scan for `V`, then pet. Release disables only after magic close; otherwise it pets and leaves hardware running. Ioctls provide support/status, keepalive, timeout set/get, and return remaining count as timeout. Reboot notifier disables user and kernel watchdogs on halt/down. The interrupt logs the imminent reset for the user watchdog or repets the kernel watchdog.

## Dependencies
- SiByte architecture headers and fixed IO_BASE/A_SCD watchdog register layout.
- IRQ 1 availability.
- Miscdevice watchdog ABI and reboot notifier API.

## Integration Points
The driver is module-init based, not platform probed. It registers `/dev/watchdog` directly and shares the interrupt handler design with optional platform code for the first watchdog.

## Risks
- Source comments warn that second-stage reset may not reset other HyperTransport-connected processors cleanly.
- Timeout is limited to about 8.3 seconds; userspace must ping frequently.
- Fixed MMIO addresses and IRQ make this highly platform-specific.
- `WDIOC_GETTIMEOUT` returns remaining count, not the configured timeout, which differs from common watchdog ABI expectations.

## Test/Build Signals
Build requires SiByte/MIPS architecture headers. Runtime tests should verify IRQ 1 handling, timeout programming in microseconds, magic-close semantics, reboot notifier disabling, and first/second expiry behavior on actual SB1 hardware.
