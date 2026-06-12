# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-peri.c

## Purpose
This file declares UniPhier peripheral-block clocks, primarily UART, I2C/FI2C, and SSI/SPI-related gate clocks for LD4- and PRO4-style SoCs.

## Important APIs/data structures
- Convenience macros such as `UNIPHIER_PERI_CLK_UART`, `UNIPHIER_PERI_CLK_I2C_COMMON`, `UNIPHIER_PERI_CLK_I2C`, `UNIPHIER_PERI_CLK_FI2C`, `UNIPHIER_PERI_CLK_SCSSI`, and `UNIPHIER_PERI_CLK_MCSSI`.
- `uniphier_ld4_peri_clk_data[]` and `uniphier_pro4_peri_clk_data[]`: static `uniphier_clk_data` arrays consumed by the core driver.

## Control flow
There is no active logic here. Probe-time registration is handled centrally by `clk-uniphier-core.c`, which turns each descriptor into a gate clock via the primitive helper.

The tables encode a small hierarchy, for example `i2c-common` gating a base clock before per-channel I2C gates on LD4, while later SoCs use FI2C-specific gates directly from `i2c`.

## Dependencies
- `clk-uniphier.h` macro definitions.
- UniPhier gate registration primitive.

## Integration points
- OF match entries in `clk-uniphier-core.c` pick these tables for compatible strings ending in `-peri-clock`.
- Peripheral device drivers use these outputs through the onecell provider.

## Risks
- The tables are purely declarative, so incorrect register/bit constants would only surface as broken peripheral clocks at runtime.
- Parent naming differences between LD4 and PRO4 style tables are subtle and easy to mis-edit.

## Test/build signals
- Build signal: table-only file linked into the UniPhier clock driver.
- Runtime signal: UART/I2C/SPI peripheral clocks should appear at the expected indices declared here.
