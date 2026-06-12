# Research: sources/linux/drivers/watchdog/sprd_wdt.c

## Purpose
This platform driver supports the Spreadtrum SP9860 watchdog. It programs split high/low load and interrupt-pretimeout registers, handles clock enablement, clears pretimeout interrupts, and registers the watchdog as a nowayout device.

## Important APIs/data structures
`struct sprd_wdt` stores MMIO base, watchdog device, enable and RTC clocks, and IRQ. Helpers lock/unlock the hardware, read the current counter, load timeout/pretimeout values, enable clocks, and disable hardware. Watchdog callbacks include start, stop, set timeout, set pretimeout, and get time left.

## Control flow
Probe maps registers, gets two clocks, requests the IRQ with `IRQF_NO_SUSPEND`, initializes watchdog limits, enables the hardware clock domain, adds a devm disable action, applies nowayout and firmware timeout, and registers the device. Start loads timeout/pretimeout after waiting for load-busy to clear, enables counter/interrupt/reset bits, and marks hardware running. The ISR clears the interrupt and notifies watchdog pretimeout.

## Dependencies
The file depends on platform resources, clock APIs, interrupts, MMIO access, sleep polling, OF matching, and watchdog core pretimeout notification.

## Integration points
It matches `sprd,sp9860-wdt`, uses `devm_watchdog_register_device()`, and wires system sleep PM to stop/disable and re-enable/restart the watchdog when active.

## Risks
The driver hard-codes nowayout with `WATCHDOG_NOWAYOUT` rather than a module parameter. `sprd_wdt_set_pretimeout()` rejects pretimeouts smaller than `min_timeout`, which is stricter than the common relation-to-timeout check and may surprise callers. Timeout loading can fail with `-EBUSY` if the hardware busy bit does not clear.

## Test/build signals
Build coverage includes IRQ, clock, and OF APIs. Runtime tests should cover clock failures, busy-bit timeout, IRQ pretimeout delivery, suspend/resume of active and inactive devices, timeout/pretimeout reload, and `get_timeleft()` conversion from 32768 Hz ticks.
