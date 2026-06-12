# Research: sources/linux/drivers/clk/mediatek/clk-mtk.h

## Purpose
This header defines the descriptor language used by MediaTek clock drivers: fixed clocks, fixed factors, composites, dividers, the aggregate `mtk_clk_desc`, and helper macros for constructing those tables compactly.

## Important APIs/data structures
- `struct mtk_fixed_clk`, `struct mtk_fixed_factor`, `struct mtk_composite`, and `struct mtk_clk_divider` model the clock types consumed by `clk-mtk.c`.
- `struct mtk_clk_desc` is the top-level per-controller manifest, bundling clock arrays, optional reset metadata, lock, notifier callback, shared-IO mode, and runtime PM requirements.
- `CLK_DUMMY` and `GATE_DUMMY()` support the compatibility workaround for DT bindings whose first real clock ID is not zero.
- Macros such as `FIXED_CLK`, `FACTOR`, `MUX_GATE`, `DIV_GATE`, and `MUX_DIV_GATE` encode common MediaTek register layouts into table entries.
- Function prototypes expose the reusable registration helpers and the common probe/remove entry points.

## Control flow
- The header itself has no runtime flow; it shapes the compile-time data that drives the registration flow in `clk-mtk.c`, `clk-mux.c`, `clk-pll.c`, and SoC-specific drivers.
- `struct mtk_clk_desc` determines which registration branches execute during probe and teardown.

## Dependencies
- Common Clock Framework types from `<linux/clk-provider.h>`.
- Spinlocks, MMIO, and the MediaTek reset definitions from `reset.h`.

## Integration points
- SoC clock drivers populate these structures and hand them to `mtk_clk_simple_probe()` or `mtk_clk_pdev_probe()`.
- The header is the contract between declarative per-SoC clock tables and the generic MediaTek registration implementation.

## Risks
- The descriptor model assumes IDs index directly into `clk_hw_onecell_data`; sparse or wrong IDs can silently leave holes or overwrite other clocks.
- Many macros encode register semantics implicitly, so a wrong shift/width/flag compiles cleanly but produces broken hardware programming.
- The dummy-clock compatibility path is necessary because DT ABI cannot be renumbered after release.

## Test/build signals
- Pure header content: build validation comes from all MediaTek clock drivers that include it.
- Exported prototypes and macros indicate it is shared infrastructure rather than one-controller-private API.
- There are no direct tests; regressions typically surface as compile errors or probe-time clock tree failures.
