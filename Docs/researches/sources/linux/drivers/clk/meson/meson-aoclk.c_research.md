# Research: sources/linux/drivers/clk/meson/meson-aoclk.c

## Purpose
This file provides the reusable probe and reset-controller helper for Meson always-on clock controller drivers. Board- or SoC-specific AO drivers provide clock/reset metadata, and this helper performs the actual registration against syscon-backed AO registers.

## Important APIs/data structures
- `meson_aoclkc_probe(struct platform_device *pdev)`: exported shared probe entry used by AO clock controller platform drivers.
- `meson_aoclk_do_reset()`: reset callback that pulses one reset bit by writing `BIT(reset[id])` into the configured AO reset register.
- `struct meson_aoclk_data`: supplied by SoC-specific code and contains `meson_clkc_data`, reset register offset, reset count, and reset bit array.
- `struct meson_aoclk_reset_controller`: runtime container holding `reset_controller_dev`, resolved `regmap`, and the immutable `meson_aoclk_data`.
- `meson_clkc_syscon_probe()`: shared clock registration helper from `meson-clkc-utils.c`.

## Control flow
1. `meson_aoclkc_probe()` looks up matched driver data with `of_device_get_match_data()`.
2. It invokes `meson_clkc_syscon_probe()` first so all clocks described by the embedded `meson_clkc_data` are registered.
3. It recovers the enclosing `meson_aoclk_data` from the `meson_clkc_data` pointer using `container_of()`.
4. It allocates a `meson_aoclk_reset_controller`, resolves the parent syscon regmap from the AO node’s parent, and initializes `reset_controller_dev`.
5. `devm_reset_controller_register()` publishes reset support to DT consumers.
6. When a consumer requests reset, `meson_aoclk_do_reset()` writes the corresponding bit to the AO reset register.

## Dependencies
- Kernel frameworks: platform driver core, reset controller framework, syscon/regmap, OF matching, devres allocation.
- Internal headers: `meson-aoclk.h`, `clk-regmap.h`.
- Shared Meson utility: `meson_clkc_syscon_probe()` from `meson-clkc-utils.c`.

## Integration points
- SoC-specific drivers such as `gxbb-aoclk.c` export `of_device_id` entries whose `.data` points at `meson_aoclk_data.clkc_data`.
- Assumes the AO clock controller node sits below a syscon parent exposing the relevant register map.
- The embedded `meson_clkc_data` allows AO clock registration and AO reset registration to share the same match data object.

## Risks
- The probe does not validate reset IDs inside `meson_aoclk_do_reset()` beyond the registered `nr_resets`; bad static metadata would cause wrong bit writes.
- Reset implementation writes a whole-bit pulse with `regmap_write()` rather than read-modify-write, so it assumes hardware interprets writes as self-clearing/reset commands.
- If clock registration succeeds but reset controller registration fails, the probe returns an error after partial clock setup; devm handles cleanup, but failure mode still matters for bring-up.
- Parent syscon topology is assumed; DT hierarchy changes can break both clock and reset registration.

## Test/build signals
- Build signals: export symbol `meson_aoclkc_probe` must match AO driver call sites and `meson_aoclk_data` layout in the header.
- Probe signal: `"failed to get regmap"` and `"failed to register reset controller"` messages identify the main runtime failure paths.
- Functional signal: AO reset consumers should observe reset lines mapped through the SoC-specific `reset[]` array, while AO clocks should already be available because probe registers clocks first.
