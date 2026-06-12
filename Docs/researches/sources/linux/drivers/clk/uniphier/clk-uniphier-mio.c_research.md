# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-mio.c

## Purpose
This file declares UniPhier Media I/O clock topologies, especially SD card clocks and USB2 gates. It is mostly data: reusable macro expansions produce fixed-factor helper clocks, SD selection muxes, and gate clocks for specific SoC families.

## Important APIs/data structures
- Macros `UNIPHIER_MIO_CLK_SD_FIXED`, `UNIPHIER_MIO_CLK_SD`, `UNIPHIER_MIO_CLK_USB2`, and `UNIPHIER_MIO_CLK_USB2_PHY`.
- `uniphier_ld4_mio_clk_data[]`: full MIO clock table for LD4-derived families.
- `uniphier_pro5_sd_clk_data[]`: smaller SD-only table for later families.
- Each table element is a `struct uniphier_clk_data` consumed by `clk-uniphier-core.c`.

## Control flow
There is no active runtime logic in this file. At probe time, `clk-uniphier-core.c` iterates these arrays and registers each entry using the primitive type indicated in the descriptor.

The SD topology is layered: fixed-factor helper clocks derive discrete source frequencies, an SD mux selects among them using per-parent masks/values, and a final gate exposes the SD output.

## Dependencies
- `clk-uniphier.h` macros and descriptor structure definitions.
- Primitive gate, mux, and fixed-factor registration helpers.

## Integration points
- `clk-uniphier-core.c` selects these tables for compatible strings like `"socionext,uniphier-ld4-mio-clock"` and `"socionext,uniphier-pro5-sd-clock"`.
- Peripheral drivers consuming SD or USB2 clocks ultimately use outputs described here.

## Risks
- The mux masks/values are encoded manually in macros; mistakes are hard to detect locally.
- The data assumes specific register spacing per channel (`0x200 * ch`), so reuse across incompatible blocks would be wrong.

## Test/build signals
- Build signal: table-only file referenced through OF match data in `clk-uniphier-core.c`.
- Runtime signal: SD clock selection should expose the discrete named intermediate rates encoded here.
