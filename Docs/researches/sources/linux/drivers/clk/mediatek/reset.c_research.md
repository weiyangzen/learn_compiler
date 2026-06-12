# Research: sources/linux/drivers/clk/mediatek/reset.c

## Purpose
This file implements the MediaTek reset-controller sidecar that can be attached to a clock controller node. It supports both single-register bit updates and separate set/clear reset banks.

## Important APIs/data structures
- `struct mtk_clk_rst_data` from `reset.h` is the runtime container holding the regmap, descriptor, and `reset_controller_dev`.
- `mtk_reset_ops` handles the simple read-modify-write reset model; `mtk_reset_ops_set_clr` handles controllers with distinct assert and deassert addresses.
- `reset_xlate()` optionally maps user-visible indices through `desc->rst_idx_map`.
- `mtk_register_reset_controller_with_dev()` is the exported integration entry point.

## Control flow
- Registration validates the descriptor, picks the correct `reset_control_ops` based on `desc->version`, resolves the node regmap, and allocates the runtime container with devm memory.
- If an index map exists, the reset controller advertises one-cell OF translation and routes requests through `reset_xlate()`; otherwise reset IDs are treated as direct bank/bit numbers.
- Assert/deassert either update a bit in place or write a one-hot bit to a set/clear register pair.
- The `.reset` operations are simple assert-then-deassert sequences without extra waits.

## Dependencies
- Reset controller core, regmap/syscon access, OF device context, and the descriptor definitions in `reset.h`.

## Integration points
- `clk-mtk.c` calls `mtk_register_reset_controller_with_dev()` after clock registration when `struct mtk_clk_desc` carries a reset descriptor.
- Device tree consumers can request resets from the same clock-controller node.

## Risks
- There is no hardware-specific delay or poll between assert and deassert, so controllers requiring pulse width guarantees must rely on the hardware tolerating back-to-back writes.
- Index-map mode rejects IDs greater than either `nr_resets` or `rst_idx_map_nr`; mismatched tables will block valid DT requests.
- All addressing is derived from `rst_bank_ofs[]`, so incorrect bank tables directly target the wrong reset register.

## Test/build signals
- Exported GPL symbol and module license show it is intended as reusable infrastructure.
- No direct tests appear in the file; validation is probe success and downstream reset consumers operating correctly.
- Build-time coverage comes from clock controller drivers that enable reset support via `struct mtk_clk_desc`.
