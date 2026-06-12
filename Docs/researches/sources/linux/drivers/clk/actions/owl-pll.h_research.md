# Research: sources/linux/drivers/clk/actions/owl-pll.h

## Purpose
Defines the metadata and constructor macros for Owl PLL clocks, including programmable, fixed-parentless, and custom-delay variants.

## Important APIs/Data Structures
- `struct clk_pll_table`: encoded value to output-rate mapping.
- `struct owl_pll_hw`: register offset, base frequency, enable bit, field shift/width, multiplier bounds, delay, optional rate table.
- `struct owl_pll`: wrapper around `owl_pll_hw` and `owl_clk_common`.
- Macros: `OWL_PLL_HW`, `OWL_PLL`, `OWL_PLL_NO_PARENT`, `OWL_PLL_NO_PARENT_DELAY`, `mul_mask()`.
- `hw_to_owl_pll()` and `owl_pll_ops`.

## Control Flow
The macros emit statically initialized PLL objects that choose a specific parenting model and delay policy. Runtime PLL operations in `owl-pll.c` use the metadata declared here to convert register values to rates and vice versa.

## Dependencies
- Includes `owl-common.h`.
- Depends on `owl-pll.c`.
- Uses generic clock init macros and `clk_ops`.

## Integration Points
- Root PLL declarations in the SoC files rely almost entirely on these macros.
- Supports table-based audio/video PLLs and calculated bus/core PLLs within one descriptor format.

## Risks
- `mul_mask()` has the same shift-width assumptions as similar helpers elsewhere.
- Width-zero fixed PLLs and table-based PLLs share one structure; callers must set mutually coherent fields.
- Static parentless declarations can hide real upstream crystal dependencies from topology readers, although this is intentional for some CMU roots.

## Test/Build Signals
- Build signal is successful macro expansion and symbol linkage.
- Runtime signal is that the declared delays and bit positions produce stable PLL behavior during probe and rate changes.
