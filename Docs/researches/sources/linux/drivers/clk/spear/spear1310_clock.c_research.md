# Research: sources/linux/drivers/clk/spear/spear1310_clock.c

## Purpose
This file builds the complete SPEAr1310 clock tree during early SoC initialization. It declares register offsets, synthesizer rate tables, parent-choice arrays, and the `spear1310_clk_init()` routine that registers root, derived, peripheral, and RAS-domain clocks.

## Important APIs/Data Structures
The central API is `void __init spear1310_clk_init(void __iomem *misc_base, void __iomem *ras_base)`. Important data structures are the many `pll_rate_tbl`, `aux_rate_tbl`, `frac_rate_tbl`, and custom `aux_clk_masks` tables, plus the parent-name arrays used by `clk_register_mux()` to bind hardware selector values to logical parent clocks.

## Control Flow
Initialization starts with fixed oscillators and pads, then builds PLL/VCO roots, fixed-factor derivatives, common peripheral synthesizers, and finally large sets of gate and mux clocks for AHB/APB devices and the separate RAS block. Registration is mostly linear and imperative: each clock is created, optionally paired with a clkdev alias for a platform device, and then used as a parent for later clocks.

## Dependencies
The file depends on Linux `clkdev` support, `linux/clk/spear.h`, raw register I/O mappings supplied by the caller, and the shared SPEAr helper constructors from `clk.h`. It also depends on a global spinlock to serialize read-modify-write access to shared clock registers.

## Integration Points
Many clkdev aliases tie clock names directly to device instances such as `e0000000.serial`, `b3000000.sdhci`, `e2000000.eth`, and the RAS peripherals under `5c...` and `5d...` addresses. The file also bridges the two register regions passed into `spear1310_clk_init()`: `misc_base` for the main SoC clocking block and `ras_base` for the RAS-specific mux and gate controls.

## Risks
The file is largely unchecked imperative setup: most registration calls are not validated before subsequent clocks are derived from them, so a single failed registration can cascade silently into later misconfiguration. It also hard-codes a large amount of parent ordering and device-name knowledge, making it sensitive to register-definition changes, board differences, and mistakes in the RAS-specific selector encodings.

## Test/Build Signals
This file is built only under `CONFIG_MACH_SPEAR1310` and runs during SoC init rather than as a probeable driver. Good signals are successful early boot clock registration, expected rates for CPU/AHB/APB and synthesizer outputs, and working device probes for the many clkdev-mapped peripherals.
