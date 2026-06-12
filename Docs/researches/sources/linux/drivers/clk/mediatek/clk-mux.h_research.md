# Research: sources/linux/drivers/clk/mediatek/clk-mux.h

## Purpose
This header defines MediaTek mux descriptors, macro families for common register layouts, and the notifier wrapper used to protect consumers while PLL parents are being retuned.

## Important APIs/data structures
- `struct mtk_mux` describes one mux/gate block: register offsets, optional HW-voter offsets, parent arrays, shifts, widths, fence bits, and the `clk_ops` implementation to use.
- Macro families such as `MUX_GATE_CLR_SET_UPD`, `MUX_GATE_FENC_CLR_SET_UPD`, and `MUX_GATE_HWV_FENC_CLR_SET_UPD` generate fully initialized `struct mtk_mux` table entries.
- `struct mtk_mux_nb` stores notifier state, including the bypass parent and the original parent index to restore after a rate change.
- Function prototypes expose `mtk_clk_register_muxes()`, `mtk_clk_unregister_muxes()`, and `devm_mtk_clk_mux_notifier_register()`.

## Control flow
- Runtime control flow lives in `clk-mux.c`; this header provides the static configuration that selects which path that implementation will take.
- The chosen macro determines whether a mux supports simple updates, fence polling, indexed parent encoding, or hardware-voter interaction.

## Dependencies
- Notifier, spinlock, and basic type support from the kernel.
- `struct clk_ops` and CCF-facing types supplied by the implementation file.

## Integration points
- Included by SoC clock description files that populate MediaTek mux tables.
- Works with `clk-mux.c` and `clk-mtk.c` to translate declarative table entries into registered clocks and optional notifiers.

## Risks
- The macros hide a large amount of register semantics; a bad offset or shift is easy to write and hard to spot in review.
- Indexed-parent variants assume the index table length matches the parent count expected by CCF.
- HW-voter fields are optional in the struct but mandatory for the HWV ops path, so descriptor and DT mismatches fail at probe time.

## Test/build signals
- Header-only infrastructure; validation comes from widespread inclusion in MediaTek clock drivers.
- The presence of several exported ops names indicates multiple hardware mux styles are supported from one contract.
- No direct tests are present; build coverage is compile-time and runtime probe behavior.
