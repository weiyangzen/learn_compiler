# Research: sources/linux/drivers/clk/mediatek/clk-pll.c

## Purpose
This file provides the core MediaTek PLL implementation: frequency calculation, prepare/unprepare logic, set-rate programming, and bulk registration helpers for PLL descriptor tables.

## Important APIs/data structures
- `struct mtk_clk_pll` from `clk-pll.h` is the runtime PLL object, with precomputed MMIO pointers to power, enable, tuner, divider, and PCW registers.
- `mtk_pll_calc_values()`, `mtk_pll_recalc_rate()`, and `mtk_pll_set_rate()` implement the PCW/post-divider math used by MediaTek PLLs.
- `mtk_pll_prepare()` and `mtk_pll_unprepare()` manage power, isolation, enable bits, optional tuner state, and optional reset-bar behavior.
- `mtk_pll_fenc_clr_set_ops` supplies an alternate `clk_ops` set for PLLs controlled through dedicated set/clear enable registers and fence state.
- `mtk_clk_register_plls()` and `mtk_clk_unregister_plls()` bulk-register or tear down per-SoC PLL tables.

## Control flow
- Rate determination clamps the requested rate against `fmax`, chooses a post-divider based on either `div_table` or the minimum VCO frequency, computes a PCW value, then uses the same math to report the rounded effective rate.
- `set_rate` disables the tuner, writes post-divider and PCW fields, toggles the change bit, optionally updates the tuner register, then re-enables tuning and waits for the hardware to settle.
- `prepare` powers on the PLL, drops isolation, sets the enable bit, applies optional `en_mask`, waits, and sets reset-bar if required; `unprepare` reverses that sequence.
- Bulk registration maps the controller MMIO window once with `of_iomap()`, registers each descriptor into `clk_data`, and unwinds on failure.

## Dependencies
- Common Clock Framework, raw MMIO accessors, OF mapping, delays, and the descriptor contract in `clk-pll.h`.

## Integration points
- SoC drivers populate `struct mtk_pll_data` tables and call the bulk registration helpers.
- `clk-pllfh.c` reuses `mtk_clk_register_pll_ops()` and the standard rate/prepare logic for frequency-hopping-capable PLLs.

## Risks
- Hardware timing is encoded as fixed microsecond delays, which assumes the listed PLL families settle within those margins.
- Descriptor fields drive all address arithmetic; a bad `pcw_reg`, `pd_reg`, or bit width corrupts programming with no extra guardrails.
- Unregister code recovers the mapped base address from one surviving clock instance, which works but is explicitly described in-source as an ugly ownership workaround.

## Test/build signals
- Exports core PLL symbols used by other MediaTek clock code.
- No dedicated test harness exists; confidence comes from compile success, probe success, and runtime PLL consumers being able to change rates.
- `MODULE_LICENSE("GPL")` and reusable exported ops mark this as shared kernel infrastructure.
