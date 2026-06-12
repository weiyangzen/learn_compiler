# Research: sources/linux/drivers/watchdog/armada_37xx_wdt.c

## Purpose
This driver supports the Marvell Armada 37xx watchdog using two hardware counters: one counter acts as the watchdog and another retriggers it without disabling the watchdog counter.

## Important APIs/Data Structures
`struct armada_37xx_watchdog` stores the watchdog device, CPU misc syscon regmap, MMIO base, clock, clock rate, and timeout in counter ticks. Important helpers are `get_counter_value()`, `set_counter_value()`, `init_counter()`, `counter_enable()`, `counter_disable()`, `armada_37xx_wdt_start()`, `armada_37xx_wdt_stop()`, `armada_37xx_wdt_ping()`, `armada_37xx_wdt_set_timeout()`, and `armada_37xx_wdt_get_timeleft()`.

## Control Flow
Probe obtains the system-controller regmap, maps counter registers, enables the clock, sets broad timeout limits, initializes timeout from module parameter or devicetree, programs counter ticks, detects already-running hardware, and registers the watchdog. Start selects counter 1 as watchdog, configures counter 0 as a one-shot retrigger source, configures counter 1 for hardware-signal retriggering, and forces the first retrigger. Ping toggles counter 0. Stop disables both counters and clears watchdog selection.

## Dependencies
The file depends on platform and OF matching, `syscon_regmap_lookup_by_phandle()`, regmap, MMIO, clocks, watchdog core, and 64-bit division helpers.

## Integration Points
It is selected by `ARMADA_37XX_WATCHDOG`, built as `armada_37xx_wdt.o`, and uses the `marvell,system-controller` devicetree phandle. Suspend stops the watchdog unconditionally; resume restarts only if the watchdog core still considers it active.

## Risks
The two-counter retrigger design assumes counter ids 0 and 1 are available and counter ids 2/3 remain untouched. Clock rate errors directly affect timeout and time-left calculations. Suspend behavior can disable a boot-running watchdog. The syscon watchdog selection register must not be shared with conflicting firmware policy.

## Test/Build Signals
Build signals include `MFD_SYSCON` and `WATCHDOG_CORE` selection. Runtime signals include valid system-controller phandle, nonzero clock rate, correct `WDOG_HW_RUNNING` detection from selector plus active bit, ping retriggering counter 1 through counter 0, and time-left matching counter value divided by clock/prescaler.
