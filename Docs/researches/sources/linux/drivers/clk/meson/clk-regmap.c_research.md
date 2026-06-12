# Research: sources/linux/drivers/clk/meson/clk-regmap.c

## Purpose
Provides the generic regmap-backed clock primitives used by the Meson clock subsystem: clock initialization, simple gates, programmable dividers, and muxes. This file is the foundational glue that lets SoC clock-description files stay mostly declarative.

## Important APIs/Data Structures
- `clk_regmap_init()`: discovers or reuses the regmap backing a `struct clk_regmap`.
- Gate helpers: `clk_regmap_gate_enable`, `clk_regmap_gate_disable`, `clk_regmap_gate_is_enabled`, and exported ops `clk_regmap_gate_ops` / `clk_regmap_gate_ro_ops`.
- Divider helpers: `clk_regmap_div_recalc_rate`, `clk_regmap_div_determine_rate`, `clk_regmap_div_set_rate`, and exported ops `clk_regmap_divider_ops` / `clk_regmap_divider_ro_ops`.
- Mux helpers: `clk_regmap_mux_get_parent`, `clk_regmap_mux_set_parent`, `clk_regmap_mux_determine_rate`, and exported ops `clk_regmap_mux_ops` / `clk_regmap_mux_ro_ops`.
- Internal data accessors from `clk-regmap.h`, such as `clk_get_regmap_gate_data`, `clk_get_regmap_div_data`, and `clk_get_regmap_mux_data`.

## Control Flow
1. `clk_regmap_init` first accepts a pre-populated `clk->map`, then tries `dev_get_regmap`, and finally falls back to `syscon_node_to_regmap` via the clock node's parent.
2. Gate operations compute whether setting or clearing the bit enables the clock, then program a single-bit mask with `regmap_update_bits`.
3. Divider operations read or encode the hardware field, delegate rounding decisions to generic clock-divider helpers, and program the result back through `regmap_update_bits`.
4. Mux operations translate between register values and parent indices, using optional value tables and the standard clock mux helper functions.

## Dependencies
- Kernel device, regmap, and syscon infrastructure.
- Common clock framework gate/divider/mux helper functions.
- The `struct clk_regmap` definitions and associated data structs from `clk-regmap.h`.

## Integration Points
- Nearly every Meson clock-controller source file depends on these ops for simple gates, muxes, and dividers.
- `clk_regmap_init` is also used by more specialized clock types such as PLL, MPLL, phase, and CPU-dynamic-divider helpers.
- The syscon fallback makes this code a bridge between early/syscon-based clock controllers and normal device-backed controllers.

## Risks
- The file contains an explicit FIXME: regmap initialization is coupled to controller implementation details, and that coupling is acknowledged as temporary.
- Returning `0` for divider recalc on read failure intentionally hints at a problem but can also hide the exact error path from callers.
- Because this layer is generic and widely reused, even small behavioral changes can ripple across many SoC clock controllers.

## Test/Build Signals
- Build signals are broad because many Meson clock objects link against these exported ops.
- Probe-time failures often manifest first here if regmap discovery fails.
- Runtime validation appears in almost every Meson clock consumer through correct gating, parent selection, divider rounding, and enabled-state reporting.
