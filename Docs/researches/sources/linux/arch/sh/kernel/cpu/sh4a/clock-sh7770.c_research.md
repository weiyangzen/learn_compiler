# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7770.c

## Purpose
Supplies SH7770-specific clock rate calculation logic for the legacy SH clock framework. Unlike later SoCs in this folder, it only provides operation callbacks and leaves additional on-chip clock registration to generic code.

## Important APIs/Data Structures
- `ifc_divisors`, `bfc_divisors`, and `pfc_divisors` model the SH7770 `FRQCR` encoding for CPU, bus, and module/master domains.
- `master_clk_init()`, `module_clk_recalc()`, `bus_clk_recalc()`, and `cpu_clk_recalc()` implement SoC-local rate decoding.
- `sh7770_clk_ops[]` is the per-role callback table exported through `arch_init_clk_ops()`.

## Control Flow
The generic SH clock layer calls `arch_init_clk_ops()` with an index representing one of the core clock roles. This file responds by returning the corresponding operation table, after which the generic framework invokes the callbacks to initialize or recalculate rates from `FRQCR`.

## Dependencies
Relies on `<asm/clock.h>` for `struct sh_clk_ops`, `<asm/freq.h>` for `FRQCR`, and `<asm/io.h>` for raw register reads. There is no local `arch_clk_init()`, so this file assumes the rest of the SH7770 clock tree is instantiated elsewhere in the platform.

## Integration Points
Integrates narrowly with the architecture clock core via `arch_init_clk_ops()`. Any driver consuming `master_clk`, module, bus, or CPU rates on SH7770 ultimately depends on these callbacks returning stable values.

## Risks
`ifc_divisors` is effectively a passthrough table of ones, so CPU-clock accuracy depends on the assumption that SH7770 CPU divider handling is encoded exactly as expected. A bad `FRQCR` decode here affects global scheduler timing, peripheral baud calculations, and timer programming.

## Test/Build Signals
The file should compile whenever SH7770 support is enabled in the SH architecture. Runtime confidence comes from early boot not reporting broken clock rates and from serial/timer peripherals working with expected divisors.
