# Research: sources/linux/drivers/clk/qcom/kpss-xcc.c

## Purpose
Provides a small KPSS auxiliary clock mux driver. It registers one clock mux that selects between PLL8 vote and PXO/QSB-style parents depending on the matched hardware layout.

## Important APIs/data structures
- `aux_parents[]` defines the two parent clocks: `"pll8_vote"` and `"pxo"`/`"pxo_board"`.
- `aux_parent_map[]` maps logical parents to hardware selector values.
- `kpss_xcc_match_table[]` distinguishes `"qcom,kpss-acc-v1"` from `"qcom,kpss-gcc"` and uses match data to select register layout behavior.
- `devm_clk_hw_register_mux_parent_data_table()` is the key API that creates the mux clock directly.

## Control flow
`kpss_xcc_driver_probe()` maps the single resource, chooses an output name and register offset based on the OF match data, registers the mux clock with parent-data and parent-map tables, and finally adds an OF clock provider with `of_clk_add_hw_provider()`. For the ACC variant it reads `clock-output-names`; otherwise it defaults to `"acpu_l2_aux"`.

## Dependencies
- Linux common clock framework mux helper APIs.
- Device tree for the MMIO resource and, for the ACC variant, `clock-output-names`.
- No regmap or Qualcomm-specific common helper layer is used here.

## Integration points
- Exposes one mux clock to CPU/L2-related consumers.
- Selects a different hardware register offset depending on whether the node is an ACC variant or a GCC variant.
- Uses firmware names for parent lookup, so parent clock naming must match DT expectations.

## Risks
- The variant-specific base offset adjustment is hardcoded and small mistakes would silently point the mux at the wrong register.
- The non-devm `of_clk_add_hw_provider()` call has no remove path in this file because the driver is module-based and simple; teardown assumptions rely on standard platform lifetime.
- Missing `clock-output-names` on the ACC variant prevents probing.

## Test/build signals
- Build validation is straightforward because the driver is small and uses only generic clock APIs.
- Probe success requires resource mapping, mux registration, and OF provider registration.
- Functional validation is whether consumers can switch/read the auxiliary parent through the published clock.
