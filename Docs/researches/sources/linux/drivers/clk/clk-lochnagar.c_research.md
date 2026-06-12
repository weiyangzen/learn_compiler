# Research: sources/linux/drivers/clk/clk-lochnagar.c

## Purpose
Implements board-level clock routing for Cirrus Logic Lochnagar 1 and 2 platforms. It exposes configurable output clocks whose enable state and parent selection are controlled through a parent MFD regmap.

## Important APIs/data structures
- `struct lochnagar_clk`: one output clock's register mapping, masks, and embedded `clk_hw`.
- `struct lochnagar_clk_priv`: provider state containing device, regmap, and the array of local clocks.
- `struct lochnagar_config`: per-board set of possible parents and clock descriptors.
- Parent tables:
  `lochnagar1_clk_parents[]` and `lochnagar2_clk_parents[]`.
- Operation set:
  `lochnagar_clk_ops`.

## Control flow
- `lochnagar_clk_probe()` fetches match data, gets the parent device's regmap, copies the static per-board clock descriptors into mutable private storage, then registers each defined clock.
- `lochnagar_clk_prepare()` and `unprepare()` set or clear the enable bit in the clock's config register.
- `lochnagar_clk_set_parent()` writes the selected source value into the source register/mask.
- `lochnagar_clk_get_parent()` reads back the current source value; on read failure it returns `clk_hw_get_num_parents(hw)` to signal invalid parent.
- `lochnagar_of_clk_hw_get()` resolves a DT clock specifier index into the corresponding `clk_hw`.
- After all clocks register, probe exposes the provider with `devm_of_clk_add_hw_provider()`.

## Dependencies
- Common clock framework.
- Regmap supplied by the parent Lochnagar MFD device.
- Device-tree match data and clock binding IDs.

## Integration points
- This driver is a child platform device layered on top of a parent Lochnagar MFD instance.
- Parent clocks are named/fw-named external clocks, letting the board route between codec, DSP, SPDIF, PMIC, and generated reference sources.
- DT consumers use numeric indices defined in `dt-bindings/clock/lochnagar.h`.

## Risks
- Probe blindly `memcpy`s a sparse static clock descriptor table into local storage; correctness depends on array sizes staying aligned with binding IDs.
- There is no rate programming logic, only parent switching and gating, so parent providers must already expose the desired rates.
- Read/write failures are logged only at debug level in most ops, which may hide board-routing issues outside debug builds.

## Test/build signals
- Standard module platform driver with OF match table.
- No local tests; the implementation is compact and mostly a regmap-backed mux/gate wrapper.
