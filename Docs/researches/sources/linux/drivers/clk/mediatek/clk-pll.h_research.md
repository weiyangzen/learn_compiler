# Research: sources/linux/drivers/clk/mediatek/clk-pll.h

## Purpose
This header defines the MediaTek PLL descriptor model, runtime PLL object, control flags, and public APIs used by the generic PLL implementation and SoC-specific clock drivers.

## Important APIs/data structures
- `struct mtk_pll_data` is the per-PLL descriptor: register offsets, bit positions, limits, optional divider table, parent name, and optional custom `clk_ops`.
- `struct mtk_clk_pll` is the runtime object holding `clk_hw` plus resolved MMIO pointers for each functional register block.
- Flags `HAVE_RST_BAR`, `PLL_AO`, and `PLL_PARENT_EN` influence prepare behavior and CCF flags.
- Public APIs include the bulk registration helpers, exported ops, rate/prepare helpers, and `mtk_clk_pll_get_base()`.

## Control flow
- The header contains no executable logic, but its fields directly control all branches in `clk-pll.c`: normal vs set/clear enable paths, tuner handling, parent enabling, reset-bar toggling, and frequency rounding.

## Dependencies
- CCF types from `<linux/clk-provider.h>` and kernel integer types.

## Integration points
- SoC PLL drivers provide `struct mtk_pll_data` arrays and rely on `clk-pll.c` to turn them into registered clocks.
- `clk-pllfh.c` embeds `struct mtk_clk_pll` inside `struct mtk_fh`, reusing the same runtime PLL core.

## Risks
- The descriptor is dense and hardware-specific; the API trusts callers to provide correct offsets, bit widths, and min/max frequency limits.
- Optional fields such as custom `ops`, custom parent names, and set/clear addresses create several valid modes, which increases configuration surface area.
- `pll_en_bit` defaults to zero when unspecified, so omitted data can accidentally look valid but target the wrong enable bit.

## Test/build signals
- Header-only shared contract with many exported prototypes.
- Build validation is indirect through every MediaTek PLL user that includes it.
- No standalone tests are defined; failures surface in compilation or during PLL registration and rate changes.
