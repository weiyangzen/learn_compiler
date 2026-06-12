# Research: sources/linux/drivers/clk/qcom/clk-pll.h

## Purpose
- Declares the public types, configuration payloads, and exported ops for the legacy Qualcomm PLL implementation in `clk-pll.c`.
- Provides the descriptor format that SoC drivers use to instantiate table-driven PLLs.

## Important APIs/Data Structures
- `struct pll_freq_tbl` describes one supported output rate using integer `L/M/N` values plus implementation-specific config bits.
- `struct clk_pll` stores register offsets, status semantics, optional post-divider geometry, the rate table, and embedded `clk_regmap`.
- `struct pll_config` is the probe-time configuration payload used by the SR helper functions.
- Exported declarations include `clk_pll_ops`, `clk_pll_vote_ops`, `clk_pll_sr2_ops`, `clk_pll_configure_sr()`, and `clk_pll_configure_sr_hpm_lp()`.

## Control Flow
- Platform drivers statically initialize `struct clk_pll`, choose one of the declared ops tables, optionally call a configure helper, and register the clock with the framework.
- Vote consumers model a logical child clock whose enable bit triggers lock polling on the actual parent PLL.

## Dependencies
- Depends on `<linux/clk-provider.h>` and `clk-regmap.h`.
- Needs the implementation in `clk-pll.c` for behavior and symbol definitions.

## Integration Points
- Commonly used by QCOM clock controllers where PLLs are simple enough not to require alpha PLL support.
- The post-divider fields allow the same struct to represent both raw PLLs and PLLs with programmable final division.

## Risks
- This header exposes raw register geometry and table-driven rate information; mistakes in static data can silently misprogram critical clocks.
- The `freq_tbl` abstraction only models listed rates, so controller authors need to ensure complete coverage for expected OPPs or display rates.

## Test/Build Signals
- Build-time validation is mostly successful static initialization and linkage.
- Runtime confidence comes from correct rate table usage and status polling in the implementation.
