# Research: sources/linux/arch/sh/kernel/cpu/sh4a/clock-sh7723.c

## Purpose
This file provides the SH7723 clock tree, extending the SH7722-style model with a larger hardware-block inventory and broader `clkdev` coverage.

## Important APIs/data structures
- Root clocks `r_clk`, `extal_clk`, `dll_clk`, and `pll_clk` with register-driven recalc callbacks.
- `div4_clks[]`, `div4_enable_clks[]`, `div4_reparent_clks[]`, `div6_clks[]`, and `mstp_clks[]` indexed by `HWBLK_*` identifiers.
- `lookups[]`: extensive device bindings for DMA, serial, SDHI, USB, display, media, storage, and timer blocks.
- `arch_clk_init()`: full registration entry point.

## Control flow
- `arch_clk_init()` chooses the PLL parent from mode pins, registers main clocks, publishes the lookup table, then registers DIV4, DIV6, and MSTP clocks in order.
- Recalc callbacks defer rate computation to current hardware register state.
- Later driver probes fetch clocks through the `clkdev` table or through common clock-tree traversal.

## Dependencies
- SH clock framework, clkdev, mode-pin probing, and raw register access.
- Tight alignment between `HWBLK_*` enumerations, `mstp_clks[]`, and `lookups[]`.

## Integration points
- Selected by SH4A Kconfig for SH7723 builds.
- A large set of peripheral drivers depend on the device IDs and gate assignments encoded here.
- Works with SH7723 setup code but owns the clock registration itself.

## Risks
- The file is lookup-heavy and easy to desynchronize from driver naming changes.
- Broad hardware coverage means a small array-index bug can affect unrelated subsystems.
- Registration uses `ret |= clk_register(...)` for main clocks, so multiple failures can accumulate without pinpointing the first broken clock.

## Test/build signals
- Build signal is successful compilation and linkage for SH7723.
- Runtime checks should span multiple subsystem classes because the lookup table is broad.
- Missing clocks for one device while others work is a likely symptom of lookup drift rather than core clock-tree failure.

