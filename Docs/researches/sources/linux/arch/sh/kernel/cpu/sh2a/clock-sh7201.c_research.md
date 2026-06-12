# Research: sources/linux/arch/sh/kernel/cpu/sh2a/clock-sh7201.c

## Purpose
Implements a CPU-specific SH clock tree, deriving core and peripheral rates from mode pins and hardware frequency-control registers.

## Important APIs/Data Structures
- Function `master_clk_init()`.
- Function `module_clk_recalc()`.
- Function `bus_clk_recalc()`.
- Function `cpu_clk_recalc()`.
- Function `arch_init_clk_ops()`.
- Key local object `static struct sh_clk_ops sh7201_master_clk_ops = {`.
- Key local object `static struct sh_clk_ops sh7201_module_clk_ops = {`.
- Key local object `static struct sh_clk_ops sh7201_bus_clk_ops = {`.

## Control Flow
The file builds a local clock tree from fixed roots, PLL recalculations, divisor tables, and MSTP gate definitions. Init code reads mode pins or FRQCR-style registers, registers the clocks, then exposes device-to-clock lookup aliases.

## Dependencies
- Includes <linux/init.h>
- Includes <linux/kernel.h>
- Includes <asm/clock.h>
- Includes <asm/freq.h>
- Includes <asm/io.h>
- Relies on the legacy SH `clk` framework and SoC frequency-control registers.

## Integration Points
- Supplies clocks or clock ops that the generic SH clock init path calls.

## Risks
Clock code is sensitive to mode-pin decoding and divisor tables. A wrong multiplier propagates into every device that relies on bus or peripheral timing.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Working timer, serial, or peripheral clocks are the practical runtime check.
