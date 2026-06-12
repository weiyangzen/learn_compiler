# Research: sources/linux/drivers/clk/mediatek/clk-mux.c

## Purpose
This file implements MediaTek mux/gate clock operations on top of regmap-backed registers, including plain set/clear muxes, fence-monitored enable paths, and hardware-voter-backed variants.

## Important APIs/data structures
- `struct mtk_clk_mux` holds the runtime wrapper: `clk_hw`, normal regmap, optional HW-voter regmap, descriptor pointer, lock, and a `reparent` flag.
- `mtk_mux_clr_set_upd_ops`, `mtk_mux_gate_clr_set_upd_ops`, `mtk_mux_gate_fenc_clr_set_upd_ops`, and `mtk_mux_gate_hwv_fenc_clr_set_upd_ops` are the exported `clk_ops` variants selected by table macros in `clk-mux.h`.
- `mtk_clk_register_muxes()` resolves the controller regmap(s) and registers each mux into `clk_hw_onecell_data`.
- `devm_mtk_clk_mux_notifier_register()` installs a notifier that temporarily switches to a bypass parent during rate changes.

## Control flow
- Enable/disable operations program `set_ofs`/`clr_ofs`; fence-aware variants poll either the fence monitor or HW-voter status registers until the hardware acknowledges the transition.
- `set_parent` reads the current mux register, translates through `parent_index` when present, writes clear/set registers, and optionally triggers the update bit.
- If a parent change happened while the gate was off, `enable` checks `reparent` and replays the update pulse so the selection becomes effective.
- Registration first resolves the normal regmap from the node, then optionally resolves the hardware-voter regmap via `mtk_clk_get_hwv_regmap()`, then instantiates each `struct mtk_clk_mux`.
- The notifier path saves the original parent on `PRE_RATE_CHANGE`, switches to a bypass parent, and restores the original selection on `POST_RATE_CHANGE` or `ABORT_RATE_CHANGE`.

## Dependencies
- Regmap, CCF, polling helpers, and the MediaTek descriptor definitions in `clk-mux.h` and `clk-mtk.h`.
- OF/syscon mapping for the controller register block and optional hardware voter.

## Integration points
- SoC-specific mux tables select one of the exported `clk_ops` structures through macros in `clk-mux.h`.
- The bypass notifier is intended for muxes fed by PLLs that need a stable temporary parent during retuning.

## Risks
- Fence and HW-voter flows depend on short polling timeouts; slow or misdescribed hardware can make enable/disable fail.
- HW-voter muxes hard-fail registration when the voter regmap is absent, which is correct for the feature but sensitive to DT wiring.
- `parent_index` translation must stay synchronized with the hardware encoding or parent selection will silently target the wrong source.

## Test/build signals
- Exports multiple `clk_ops` and registration helpers, showing it is shared clock infrastructure.
- No dedicated tests exist in the file; correctness is mostly exercised by probe-time registration and runtime parent/rate changes on MediaTek SoCs.
- `MODULE_LICENSE("GPL")` confirms this is shipped as reusable kernel clock support.
