# Research: sources/linux/drivers/watchdog/renesas_wdt.c

## Purpose
This watchdog-core driver supports Renesas R-Car WDT watchdog blocks. It programs keyed WDT registers, manages runtime PM around the watchdog clock, reports bootstatus from overflow flags, and provides restart support.

## Important APIs/Data Structures
- `struct rwdt_priv` stores MMIO base, embedded `watchdog_device`, clock rate, selected clock divider index, and clock handle.
- `clk_divs[]` defines supported divider values.
- `rwdt_write()` adds required register write keys for counter and control registers.
- `rwdt_init_timeout()`, `start()`, `stop()`, `get_timeleft()`, and `restart()` implement watchdog ops.
- Optional R-Car Gen2 SMP blacklist data is expressed in `rwdt_quirks_match`.

## Control Flow
Probe rejects blacklisted SoC/SMP combinations, maps registers, obtains the clock, enables runtime PM long enough to read clock rate and boot overflow status, selects the largest usable divider that keeps clocks-per-second under the 16-bit counter range, initializes watchdog limits, and registers with watchdog core. If firmware left the timer running, probe restarts it with driver-selected settings and marks `WDOG_HW_RUNNING`. Start stops the timer, waits hardware cycles, loads the counter, sets divider/reset registers, waits for write completion, and enables. Stop clears TME, waits, and runtime-suspends the device. Restart is atomic-safe: it enables the clock, programs a short timeout with the smallest divider, polls write-complete atomically, and waits for reset.

## Dependencies
- R-Car compatible strings `renesas,rcar-gen2-wdt`, `gen3`, and `gen4`.
- Runtime PM and clock framework.
- Optional `CONFIG_ARCH_RCAR_GEN2 && CONFIG_SMP` SoC revision matching.
- Watchdog core and platform MMIO resources.

## Integration Points
The driver registers a watchdog-core device with magic close, keepalive, timeout, card-reset bootstatus, time-left, and restart support. PM sleep hooks stop/restart active watchdogs across suspend/resume. `watchdog_stop_on_unregister()` is used for cleanup.

## Risks
- Clock divider selection is central; unsupported clock rates fail probe or miscompute timeout if platform clock data is wrong.
- Register writes require magic key patterns; missing them would silently fail on hardware.
- Restart avoids sleeping APIs and uses atomic polling, so changes must preserve atomic-context safety.
- Early R-Car Gen2 reset behavior is blacklisted only under specific config combinations.

## Test/Build Signals
Build requires Renesas platform support, clk, runtime PM, sys_soc for blacklist builds, and watchdog core. Runtime tests should cover bootloader-enabled watchdog detection, timeout limits, get-timeleft accuracy, suspend/resume, restart, and blacklisted SoC handling.
