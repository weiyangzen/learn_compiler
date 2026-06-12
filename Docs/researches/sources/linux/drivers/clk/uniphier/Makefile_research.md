# Research: sources/linux/drivers/clk/uniphier/Makefile

## Purpose
This Makefile enumerates the object files that make up the UniPhier clock driver. It shows the implementation split between core registration code, primitive clock types, and SoC/block-specific clock data tables.

## Important APIs/data structures
- `obj-y += clk-uniphier-core.o`: always builds the core platform driver when this directory is enabled.
- Primitive implementations: `clk-uniphier-cpugear.o`, `clk-uniphier-fixed-factor.o`, `clk-uniphier-fixed-rate.o`, `clk-uniphier-gate.o`, `clk-uniphier-mux.o`.
- Data-only or mostly declarative block files: `clk-uniphier-sys.o`, `clk-uniphier-mio.o`, `clk-uniphier-peri.o`.

## Control flow
There is no runtime control flow. At build time, enabling the UniPhier directory causes these objects to be linked together into the kernel image.

## Dependencies
- Gated externally by `CLK_UNIPHIER` from `Kconfig`.
- Implicitly depends on shared declarations in `clk-uniphier.h`.

## Integration points
- The object list reveals the architecture: `clk-uniphier-core.c` dispatches over the primitive registration helpers, while the `sys`, `mio`, and `peri` files provide `uniphier_clk_data` arrays matched by compatible strings.

## Risks
- Omitting one primitive object would break the type switch in `clk-uniphier-core.c`.
- Because the list is unconditional `obj-y`, symbol or data mismatches across files fail at link time rather than via runtime probing.

## Test/build signals
- Build signal: this file is the definitive per-directory compilation manifest for the UniPhier clock driver.
- Build signal: successful link implies the primitive registration helpers referenced by `clk-uniphier-core.c` are all present.
