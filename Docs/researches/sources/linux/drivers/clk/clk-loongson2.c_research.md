# Research: sources/linux/drivers/clk/clk-loongson2.c

## Purpose
Provides a table-driven clock driver for several Loongson-2 SoC families (`ls2k0300`, `ls2k0500`, `ls2k1000`, `ls2k2000`). It supports PLL, frequency-scale, divider, gate, and fixed-rate clocks from one platform-driver implementation.

## Important APIs/data structures
- `struct loongson2_clk_provider`: owns MMIO base, device pointer, spinlock, and flexible-array `clk_hw_onecell_data`.
- `struct loongson2_clk_data`: custom runtime object for PLL and scale clocks.
- `struct loongson2_clk_board_info`: declarative per-clock metadata used by all variants.
- Variant tables:
  `ls2k0300_clks[]`, `ls2k0500_clks[]`, `ls2k1000_clks[]`, `ls2k2000_clks[]`.
- Custom ops:
  `loongson2_pll_recalc_ops` and `loongson2_freqscale_recalc_ops`.

## Control flow
- `loongson2_clk_probe()` selects the variant table from OF match data, reads the external reference-clock name, computes the provider array size from the largest clock ID, allocates provider state, maps MMIO, seeds unused IDs with `-ENOENT`, then iterates through the variant table.
- For each entry it chooses a registration path by `type`:
  custom `loongson2_clk_register()` for PLL and SCALE,
  `devm_clk_hw_register_divider()` for divider clocks,
  `devm_clk_hw_register_gate()` for gate clocks,
  `devm_clk_hw_register_fixed_rate()` for fixed outputs.
- PLL rate calculation reads a 64-bit register (`readq`) and computes `parent * mult / div`.
- Scale clocks decode a divisor field and optional mode bit; mode zero uses `(parent * scale) / 8`, mode one uses `parent / scale`.
- After all entries register, probe exposes the onecell provider via `devm_of_clk_add_hw_provider()`.

## Dependencies
- Common clock framework gate/divider/fixed-rate helpers.
- 64-bit register access via `io-64-nonatomic-lo-hi.h`.
- OF match data and platform-driver infrastructure.

## Integration points
- One implementation adapts to four hardware layouts entirely through the declarative board-info tables.
- Parent names are either other locally registered clocks or the first DT parent reference clock.
- The common gate helper is reused for variants that encode enable bits in control registers.

## Risks
- Probe assumes IDs in the board-info tables are dense enough that indexing by `data[i]` while looping `i < clks_num` remains valid; sparse or reordered tables would break this logic.
- Several variants depend on 64-bit register layouts and special offset handling, especially the LS2K1000 HDA comment path.
- Custom PLL/scale clocks are read-only from the CCF perspective; unsupported future dynamic rate changes would need new ops.

## Test/build signals
- Standard module platform driver with four OF compatibles.
- No local tests; the main signal is the highly declarative registration model and use of stock CCF helpers for most clock types.
