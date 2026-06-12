# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7780.c

## Purpose
Implements SH7780 clock-framework support, including the core divider callbacks and registration of an extra SHyway interconnect clock that is not part of the generic CPG setup.

## Important APIs/Data Structures
- `ifc_divisors`, `bfc_divisors`, `pfc_divisors`, and `cfc_divisors` capture the SH7780 divider lookup tables for `FRQCR`.
- `master_clk_init()`, `module_clk_recalc()`, `bus_clk_recalc()`, `cpu_clk_recalc()`, and `shyway_clk_recalc()` form the SH7780-specific `struct sh_clk_ops` callbacks.
- `sh7780_shyway_clk`, `sh7780_onchip_clocks[]`, and `lookups[]` describe the extra derived clock exported to consumers as `shyway_clk`.

## Control Flow
`arch_init_clk_ops()` provides the generic clock code with the correct per-role operation table. `arch_clk_init()` then initializes common CPG clocks, acquires `master_clk`, parents the local SHyway clock from it, registers that clock, and adds the `clkdev` alias so device drivers can resolve it by name.

## Dependencies
Uses the same legacy SH clock interfaces as other SH4A clock files: `cpg_clk_init()`, `clk_register()`, and `clkdev_add_table()` from the clock subsystem, plus raw `FRQCR` reads via `<asm/io.h>`.

## Integration Points
Ties into the architecture clock bootstrap and any device that needs the SHyway fabric rate. The `CLKDEV_CON_ID("shyway_clk", ...)` entry is the explicit integration surface for consumers outside the generic clock tree.

## Risks
Divider arrays contain a few repeated or placeholder values, so undocumented `FRQCR` encodings would quietly produce misleading rates instead of failing fast. Because the file derives rates directly from hardware state, boot firmware and board code must program the root clock consistently before Linux probes dependent devices.

## Test/Build Signals
Build success requires the legacy SH clock framework and SH7780 platform support. Practical runtime signals are successful registration of the extra SHyway clock and correct behavior of devices that depend on bus and peripheral timing.
