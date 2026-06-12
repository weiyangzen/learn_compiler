# Research: sources/linux/drivers/clk/samsung/clk-pll.h

## Purpose
This header defines the Samsung PLL taxonomy and the rate-table macros shared by Samsung clock drivers. It is the contract between SoC-specific clock descriptions and the generic PLL implementation in `clk-pll.c`.

## Important APIs/Data Structures
- `enum samsung_pll_type` enumerates all supported PLL hardware encodings, from older `pll_2126`/`pll_3000` blocks to newer fractional variants such as `pll_a9fraco`.
- `struct samsung_pll_rate_table` stores a target `rate` plus encoded divider and tuning fields such as `mdiv`, `pdiv`, `sdiv`, `kdiv`, `afc`, `mfr`, `mrr`, and `vsel`.
- Macros such as `PLL_RATE`, `PLL_VALID_RATE`, `PLL_35XX_RATE`, `PLL_36XX_RATE`, `PLL_4600_RATE`, and `PLL_A9FRACO_RATE` generate table entries while checking the arithmetic against an expected output rate at compile time.

## Control Flow
This header has no executable control flow. Its main role is to let SoC clock files declare static rate tables and select the correct `enum samsung_pll_type`, after which `clk-pll.c` interprets those declarations at registration time.

## Dependencies
- Relies on common kernel integer helpers such as `BIT()` and `BUILD_BUG_ON_ZERO()` from normal Linux headers included transitively by its users.
- Is included by Samsung-specific registration headers such as `clk.h` and by SoC clock driver source files.

## Integration Points
- Used directly by `clk-pll.c` to decide behavior per PLL type.
- Used by SoC clock description files to build `struct samsung_pll_clock` arrays and optional rate tables.
- The compile-time validation macros help catch incorrect frequency tables before those tables reach runtime registration.

## Risks
- The file documents that rate tables must be sorted in descending order, but that invariant is only a comment; misuse is not prevented here.
- The enum is effectively ABI within the Samsung clock codebase: adding or reclassifying a type requires matching support in `clk-pll.c`.
- The macros embed the exact arithmetic model; if a hardware family deviates from those formulas, generated tables can be misleading even if compilation succeeds.

## Test/Build Signals
- Strongest signal is compile-time: the `*_VALID_RATE` macros trigger build failures when a declared tuple does not produce the expected frequency.
- Runtime validation is indirect and occurs only when consuming drivers register PLLs and call into `clk-pll.c`.
