# Research: sources/linux/drivers/clk/visconti/pll.h

## Purpose
This header defines the provider container, rate-table format, and registration interfaces for Visconti PLL clocks.

## Important APIs/Data Structures
- `struct visconti_pll_provider` owns the mapped base, DT node, and one-cell hardware clock array.
- `VISCONTI_PLL_RATE()` is the initializer macro for discrete PLL settings.
- `struct visconti_pll_rate_table` stores the full programming tuple for a supported rate.
- `struct visconti_pll_info` describes one PLL instance for SoC-specific lists.
- Declares `visconti_init_pll()` and `visconti_register_plls()`.

## Control Flow
- SoC files build `visconti_pll_info` arrays and pass them into the generic helper implementations declared here.

## Dependencies
- Depends on common clock framework types, regmap headers, and spinlock types.

## Integration Points
- Shared by `pll.c` and `pll-tmpv770x.c`.
- Provides the descriptor contract between generic PLL code and SoC-specific clock definitions.

## Risks
- Rate tables are discrete and must stay sorted if consumers rely on descending-order search behavior.
- The provider contains a flexible `clk_data` tail, so callers must allocate it with the correct number of clock slots.

## Test/Build Signals
- No direct tests.
- Build success depends on matching structure layout between declarations and implementation.
