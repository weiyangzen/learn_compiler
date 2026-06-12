# Research: sources/linux/drivers/clk/mediatek/reset.h

## Purpose
This header declares the MediaTek reset-controller descriptor model used by clock controller drivers that also expose reset lines through the same regmap-backed node.

## Important APIs/data structures
- `RST_NR_PER_BANK` fixes the bank size at 32 reset bits.
- `enum mtk_reset_version` selects the hardware access style: `MTK_RST_SIMPLE` or `MTK_RST_SET_CLR`.
- `struct mtk_clk_rst_desc` describes bank offsets, bank count, and an optional index-remapping table.
- `struct mtk_clk_rst_data` is the runtime state consumed by `reset.c`.
- `mtk_register_reset_controller_with_dev()` is the public registration API.

## Control flow
- The header contains only declarations, but its fields determine the runtime branch in `reset.c`: direct bit update vs set/clear writes, direct ID handling vs OF remapping, and total reset count.

## Dependencies
- Reset controller core, regmap-backed runtime use, and kernel integer types.

## Integration points
- Referenced by `clk-mtk.h` so reset registration can be folded into the generic MediaTek clock probe path.
- SoC-specific clock controller drivers provide static `mtk_clk_rst_desc` instances to describe their reset banks.

## Risks
- `rst_bank_ofs`, `rst_idx_map`, and their counts are plain pointers and lengths, so stale or mis-sized static arrays will compile but break runtime addressing.
- The published reset-bank offset macros are infrastructure constants, but only some platforms use them; drivers still need to select the right table explicitly.
- Version selection is coarse-grained and assumes the whole controller follows one access model.

## Test/build signals
- Header-only contract with one exported registration prototype.
- Build validation depends on inclusion by MediaTek clock/reset controller drivers.
- No direct tests exist; integration issues show up during reset registration or consumer use.
