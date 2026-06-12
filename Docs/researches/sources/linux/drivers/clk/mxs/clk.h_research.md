# Research: sources/linux/drivers/clk/mxs/clk.h

## Purpose
Declares the reusable MXS clock-constructor APIs and inline wrappers that the i.MX23 and i.MX28 clock-tree files use to build their providers.

## Important APIs/Data Structures
- Declares `mxs_clk_wait()` and the constructor functions `mxs_clk_pll()`, `mxs_clk_ref()`, `mxs_clk_div()`, and `mxs_clk_frac()`.
- Exposes `mxs_lock` to all helpers that need synchronized MMIO access.
- Defines `SET` and `CLR` offsets used by MXS register blocks.
- Inline wrappers `mxs_clk_fixed()`, `mxs_clk_gate()`, `mxs_clk_mux()`, and `mxs_clk_fixed_factor()` map common MXS cases onto standard CCF helpers with the right lock and flags.

## Control Flow
This header contains no runtime flow by itself. It standardizes how the SoC-specific files instantiate clocks and how helper implementations coordinate register access.

## Dependencies
Depends on `<linux/clk-provider.h>` for the public CCF types and on the implementation files in the same directory that define the declared constructors and shared spinlock.

## Integration Points
Acts as the contract between the generic MXS clock primitives and the SoC-specific `clk-imx23.c`/`clk-imx28.c` tree descriptions.

## Risks
The inline wrappers bake in policy flags such as `CLK_SET_RATE_PARENT`, `CLK_SET_RATE_NO_REPARENT`, and `CLK_GATE_SET_TO_DISABLE`. Changing those defaults would affect every MXS clock instantiated through this header.

## Test/Build Signals
A build that compiles both MXS SoC files is enough to validate the declarations and inline wrappers stay aligned with the implementation signatures and expected CCF helper APIs.
