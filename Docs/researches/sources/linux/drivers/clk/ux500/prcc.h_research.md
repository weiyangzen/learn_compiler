# Research: sources/linux/drivers/clk/ux500/prcc.h

## Purpose
This header defines the PRCC namespace layout used by Ux500 clock and reset code.

## Important APIs/Data Structures
- `PRCC_NUM_PERIPH_CLUSTERS` and `PRCC_PERIPHS_PER_CLUSTER` define the flattened indexing scheme used for per-cluster clocks and resets.
- `enum clkrst_index` names the PRCC register blocks that actually exist: 1, 2, 3, 5, and 6.

## Control Flow
- There is no runtime logic.
- Other files use the enum to index arrays of PRCC base addresses and to flatten DT arguments into one-dimensional tables.

## Dependencies
- Pure local header with no external includes.

## Integration Points
- `u8500_of_clk.c` uses these constants to size `prcc_pclk` / `prcc_kclk` arrays.
- `reset-prcc.c` uses the same layout to translate reset specifiers and base address arrays.

## Risks
- The missing `CLKRST4` is encoded by omission, so any code that assumes contiguous PRCC numbering will be wrong.
- Array sizes based on `(PRCC_NUM_PERIPH_CLUSTERS + 1) * PRCC_PERIPHS_PER_CLUSTER` intentionally over-allocate to preserve direct indexing by real PRCC number.

## Test/Build Signals
- No tests or build directives exist here.
- Build success depends on consumers honoring the non-contiguous PRCC numbering scheme.
