# Research: sources/linux/drivers/clk/sophgo/clk-cv18xx-pll.h

## Purpose
Defines the data structures, field macros, and object-construction helpers for CV18xx PLL clock instances.

## Important APIs/Data Structures
- `struct cv1800_clk_pll_limit` describes valid ranges for pre-divider, divider, post-divider, `ictrl`, and `mode`.
- `struct cv1800_clk_pll_synthesizer` holds fractional-mode control bits and registers.
- `struct cv1800_clk_pll` combines common clock state with PLL register metadata, power/status bits, limit tables, and optional synthesizer data.
- Field helpers such as `PLL_GET_PRE_DIV_SEL()`, `PLL_SET_DIV_SEL()`, and `PLL_COPY_REG()`.
- Macros `CV1800_INTEGRAL_PLL` and `CV1800_FACTIONAL_PLL` build static PLL objects.

## Control Flow
This header supplies the declarative pieces used by `clk-cv18xx-pll.c` and `clk-cv1800.c`. The macros construct embedded `clk_hw` objects with the correct `clk_ops`, while the field helpers standardize how implementation code extracts and updates packed PLL control bits.

## Dependencies
- Includes `clk-cv18xx-common.h` for shared clock state and field helpers.
- Depends on generic bitfield helpers through the included common header.

## Integration Points
- Internal ABI between the top-level CV1800 clock table and the PLL operation implementation.
- Encodes whether a given PLL supports integral-only or fractional behavior.

## Risks
- Packed-field helper misuse is easy because the PLL control register carries several unrelated parameters in one word.
- The fractional PLL path depends on `pll_limit[2]` usage in the implementation, so callers must supply limit arrays with the expected layout.

## Test/Build Signals
- Build signal: header-only support library for CV18xx PLL instantiation.
- No direct tests or runtime logic exist here.
