# Research: sources/linux/arch/arm/mach-omap2/timer.c

## Purpose
Initializes the OMAP5/DRA7 realtime counter used as the architected timer frequency source. It programs numerator/denominator registers based on `sys_clkin`, handles DRA7 erratum i856, and publishes the resulting `CNTFRQ` to secure firmware.

## Important APIs/Data Structures
Notable callable symbols: `set_cntfreq`, `omap_smc1`, `realtime_counter_init`, `ioremap`, `pr_err`, `clk_get`, `iounmap`, `clk_get_rate`.
Notable structs/types: `clk`.
Notable constants/macros: `REALTIME_COUNTER_BASE`, `INCREMENTER_NUMERATOR_OFFSET`, `INCREMENTER_DENUMERATOR_RELOAD_OFFSET`, `NUMERATOR_DENUMERATOR_MASK`.

## Control Flow
`omap5_realtime_timer_init()` is the entry point: it initializes clocks, calls `realtime_counter_init()` to map the master counter and program numerator/denominator registers, then invokes `timer_probe()`. The core branch chooses one of several `sys_clkin` ratios, with a DRA7-specific erratum path that derives the counter rate from emulated 32kHz behavior before publishing `arch_timer_freq` via `set_cntfreq()`.

## Dependencies
Direct include dependencies: `linux/clk.h`, `linux/clocksource.h`, `soc.h`, `common.h`, `control.h`, `omap-secure.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `timer_probe`.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
