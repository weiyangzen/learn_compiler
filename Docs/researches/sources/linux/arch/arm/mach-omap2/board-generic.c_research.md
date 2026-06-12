# Research: sources/linux/arch/arm/mach-omap2/board-generic.c

## Purpose
Provides generic DT-based machine descriptors for many OMAP2+ SoCs and a small amount of shared machine initialization logic.

## Important APIs/data structures
- `omap_dt_match_table[]`: device-tree compatibles passed to `pdata_quirks_init()`.
- `omap_generic_init()`: shared machine init that applies pdata quirks and registers the SoC device.
- `omap_init_time_of()`: shared timer/clock init via `omap_clk_init()` and `timer_probe()`.
- Numerous `DT_MACHINE_START` blocks covering OMAP2420/2430/3/4/5, AM33xx, AM43xx, TI81xx, and DRA7 variants.
- `rx51_reserve()` and `rx51_set_system_rev()` for Nokia N900-specific legacy userspace support.

## Control flow
Machine selection is driven by DT compatibility. Each `DT_MACHINE_START` instance wires platform-specific `map_io`, `init_early`, `init_irq`, `init_late`, `restart`, and timer functions while reusing shared helpers where possible. The N900 path reserves and saves ATAGs before generic reserve handling. Non-SMP AM437x builds get a dummy `tick_broadcast()` symbol to satisfy broadcast timer expectations.

## Dependencies
Depends on generic ARM machine macros, DT matching, the OMAP common init helpers declared in `common.h`, and restart functions implemented in separate files such as `am33xx-restart.c`.

## Integration points
This file is the runtime entry point linking DT compatibles to the rest of mach-omap2: clock init, SoC init, restart hooks, GIC setup, late init, and board-specific reserve behavior. It is the main consumer of the config symbols and restart implementations declared elsewhere in the subset.

## Risks
The file mixes many SoC families in one compilation unit, so accidental cross-family edits are easy. Correct boot depends on each `DT_MACHINE_START` wiring the right early init and restart functions. The legacy ATAG preservation path for RX-51 is intentionally special-case and can be brittle.

## Test/build signals
Build signals follow Kconfig gating for each `DT_MACHINE_START`. Runtime signals are correct boot selection by compatible string, proper timer bring-up, and working reboot paths for each family. The N900-specific `/proc/atags` and `system_rev` behavior is another observable signal.
