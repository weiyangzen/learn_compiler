# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7366.c

## Purpose
This file implements the SH7366 clock tree, structurally similar to SH7343 but with a different MSTP inventory and device lookup table.

## Important APIs/data structures
- Root clocks `r_clk`, `extal_clk`, `dll_clk`, `pll_clk` and their recalc callbacks.
- `main_clks[]`, `div4_clks[]`, `div6_clks[]`, and `mstp_clks[]`: SH7366 clock hierarchy.
- `lookups[]`: clock-to-device bindings for serial, DMA, storage, display, media, and system blocks.
- `arch_clk_init()`: initialization entry point.

## Control flow
- `arch_clk_init()` selects the PLL parent from mode pins, registers the main clocks, publishes the lookup table, and registers DIV4, DIV6, and MSTP clocks.
- Recalc callbacks derive DLL/PLL rates dynamically from hardware registers.
- Peripheral drivers later fetch their clocks through the `clkdev` lookup table built here.

## Dependencies
- SH clock framework, mode-pin helpers, raw hardware register access, and clkdev support.
- SH7366-specific MSTP register layout and device naming.

## Integration points
- Chosen by the SH4A makefile for SH7366 systems.
- Supplies clock bindings consumed by SH7366 platform drivers and setup code.
- Shares the same high-level init pattern as nearby SH4A clock files, so common infrastructure expectations apply.

## Risks
- Similarity to other SH4A clock files increases copy/paste drift risk.
- A wrong `lookups[]` device string can break only one driver while the rest of the tree appears healthy.
- Registration failures in the middle of `arch_clk_init()` can be hard to diagnose without detailed logs.

## Test/build signals
- Build signal is correct SH7366-only clock backend compilation.
- Runtime validation should cover clock lookups for serial, storage, display, and media blocks.
- Missing peripheral clocks or wrong frequencies indicate likely table issues here.

