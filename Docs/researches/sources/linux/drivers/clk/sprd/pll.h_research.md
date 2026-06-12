# Research: sources/linux/drivers/clk/sprd/pll.h

## Purpose
This header defines the programmable PLL descriptor format for Spreadtrum clock drivers and the macro set used to instantiate SoC-specific PLL objects. It captures how a PLL’s analog factors are laid out in registers and what auxiliary policy is needed for rate programming.

## Important APIs/Data Structures
`struct clk_bit_field` describes one factor’s shift and width; the enum ending in `PLL_FACT_MAX` names the supported factors such as `PLL_DIV_S`, `PLL_NINT`, `PLL_KINT`, and `PLL_POSTDIV`. `struct sprd_pll` stores register count, ibias table, factor array, delay, scaling constants `k1/k2`, FVCO policy, and embedded `sprd_clk_common`. Macros like `SPRD_PLL_WITH_ITABLE_1K`, `SPRD_PLL_WITH_ITABLE_K_FVCO`, `SPRD_PLL_FW_NAME`, and `SPRD_PLL_HW` generate statically initialized PLL objects using different parent-binding styles.

## Control Flow
The header itself is declarative, but it determines how `pll.c` interprets hardware by providing the factor array and auxiliary tables. `hw_to_sprd_pll()` is the common conversion helper from generic `clk_hw` to concrete `sprd_pll`, and every instantiated object points its `hw.init` at `sprd_pll_ops`.

## Dependencies
It depends on `common.h` and the generic clock framework. The data encoded here is consumed entirely by `pll.c`, which assumes factor positions are expressed as bit offsets across a conceptual packed register array.

## Integration Points
The SC9860 and SC9863A drivers define many `clk_bit_field` arrays and ibias tables, then instantiate concrete PLLs through these macros. The header therefore forms the contract between SoC analog register descriptions and the shared PLL implementation.

## Risks
The factor-description model is powerful but unforgiving; a single wrong shift or width corrupts rate math and programming. The semantic meaning of `fflag` and `fvco` is also non-obvious to casual readers, so future maintainers can misapply the macros unless they first understand the post-divider policy in `pll.c`.

## Test/Build Signals
Compile success for large SoC PLL tables is the first signal. Runtime validation comes from correct recalculated frequencies, stable fixed-factor derivatives of parent PLLs, and successful PLL reprogramming where supported.
