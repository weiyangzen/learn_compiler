# Research: sources/linux/drivers/clk/davinci/pll.h

## Purpose
This header defines the data contracts and exported helper prototypes for the DaVinci PLL subsystem. It is the interface between generic PLL controller code and SoC-specific topology description files.

## Important APIs/Data Structures
- Flag sets `PLL_*` and `SYSCLK_*` describe controller quirks and output-clock behavior.
- `struct davinci_pll_clk_info` captures PLL-level capabilities, rate bounds, unlock bits, and multiplier limits.
- `struct davinci_pll_sysclk_info` describes each SYSCLKn output; the `SYSCLK()` macro instantiates these definitions compactly.
- `struct davinci_pll_obsclk_info` defines OBSCLK parent arrays, selector tables, and masks.
- Declares the generic registration APIs and DA850-specific init entry points.

## Control Flow
- There is no runtime logic here; the file shapes how `pll.c` interprets per-SoC metadata.
- SoC source files fill these structures and pass them into helpers like `davinci_pll_clk_register()` and `of_davinci_pll_init()`.

## Dependencies
- Pulls in bit operations, common clock types, OF node types, regmap types, and standard integer definitions.
- Shared by both generic and platform-specific DaVinci clock sources.

## Integration Points
- Central interface for `pll.c` and `pll-da850.c`.
- Encodes stable field names and flag semantics that other DaVinci files depend on for parent naming and registration behavior.

## Risks
- Flag misuse is high impact because generic code branches heavily on these bits for rate propagation, fixed-divider handling, and bypass behavior.
- The `SYSCLK()` macro hardcodes parent naming conventions in string form; mismatches can break downstream composite registration.

## Test/Build Signals
- Header-only file, so verification is indirect: successful compilation of `pll.c` and the SoC description sources proves contract consistency.
- Any struct or flag drift tends to surface as compile-time breakage or runtime parent-name resolution failures.
