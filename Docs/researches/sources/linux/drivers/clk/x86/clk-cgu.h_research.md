# Research: sources/linux/drivers/clk/x86/clk-cgu.h

## Purpose
This header defines the descriptor language, runtime structures, and register helper functions used by the LGM CGU clock implementation.

## Important APIs/Data Structures
- Runtime types: `lgm_clk_mux`, `lgm_clk_divider`, `lgm_clk_ddiv`, `lgm_clk_gate`, `lgm_clk_pll`, and `lgm_clk_provider`.
- Descriptor types: `lgm_pll_clk_data`, `lgm_clk_ddiv_data`, and `lgm_clk_branch`.
- Descriptor macros: `LGM_PLL`, `LGM_DDIV`, `LGM_MUX`, `LGM_DIV`, `LGM_GATE`, `LGM_FIXED`, and `LGM_FIXED_FACTOR`.
- Helper flags such as `CLOCK_FLAG_VAL_INIT`, `MUX_CLK_SW`, `GATE_CLK_HW`, and `DIV_CLK_NO_MASK`.
- Inline register accessors `lgm_set_clk_val()` and `lgm_get_clk_val()`.

## Control Flow
- SoC-specific code creates static descriptor arrays using the macros.
- Generic implementation files read those descriptors and instantiate framework clocks accordingly.
- Inline helpers centralize bitfield update and readback on a regmap-backed CGU register space.

## Dependencies
- Depends on regmap and common clock framework type definitions through consumers.

## Integration Points
- Shared by `clk-cgu.c`, `clk-cgu-pll.c`, and `clk-lgm.c`.
- Acts as the contract between generic helper code and LGM-specific clock topology tables.

## Risks
- Several macros overload fields for different clock types, which keeps tables compact but makes misuse easy.
- `lgm_get_clk_val()` warns and returns `0` on regmap read failure, which can hide underlying hardware access issues in rate calculations.

## Test/Build Signals
- No direct tests.
- Build success depends on descriptor consumers and helpers staying structurally aligned.
