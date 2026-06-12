# Research: sources/linux/arch/sh/kernel/cpu/clock-cpg.c

## Purpose
Provides the generic SH clock-pulse-generator bootstrap clocks and publishes them into the legacy `clk` framework.

## Important APIs/Data Structures
- Function `cpg_clk_init()`.
- Function `arch_clk_init()`.
- Key local object `static struct clk master_clk = {`.
- Key local object `static struct clk peripheral_clk = {`.
- Key local object `static struct clk bus_clk = {`.

## Control Flow
Initialization walks the fixed `onchip_clocks[]` order, lets the CPU family provide operations with `arch_init_clk_ops()`, registers available clocks, publishes lookup aliases, and finally exposes a weak `arch_clk_init()` compatibility wrapper.

## Dependencies
- Includes <linux/clk.h>
- Includes <linux/compiler.h>
- Includes <linux/slab.h>
- Includes <linux/io.h>
- Includes <linux/clkdev.h>
- Includes <asm/clock.h>
- Relies on the legacy SH `clk` framework and SoC frequency-control registers.

## Integration Points
- Supplies clocks or clock ops that the generic SH clock init path calls.

## Risks
Clock registration order matters, and the file says so explicitly. Reordering parents or aliases can leave consumers bound to the wrong source rate.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Working timer, serial, or peripheral clocks are the practical runtime check.
