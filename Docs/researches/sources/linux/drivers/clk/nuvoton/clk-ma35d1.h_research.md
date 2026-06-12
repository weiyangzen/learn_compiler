# Research: sources/linux/drivers/clk/nuvoton/clk-ma35d1.h

## Purpose
Public local header for the MA35D1 clock directory, exposing the custom PLL and ADC-divider registration helpers used by the top-level provider.

## Important APIs/Data Structures
- Declares `ma35d1_reg_clk_pll()` for registering one MA35D1 PLL as a `clk_hw`.
- Declares `ma35d1_reg_adc_clkdiv()` for the ADC-specific divider implementation with custom table generation and update masking.

## Control Flow
This header contains no runtime logic. It defines the interface boundary between `clk-ma35d1.c` and the helper implementation files.

## Dependencies
The prototypes depend on CCF types such as `struct clk_hw`, the Linux device model, and the shared spinlock type used for synchronized register writes.

## Integration Points
Included by all three MA35D1 source files so the main provider can call the helper constructors while the helper files can export symbols with a shared signature.

## Risks
The two helpers are specialized to MA35D1 register semantics; broadening these signatures without updating all callers would make the tree compile but mis-program hardware. Because the header is small, prototype drift is likely to appear first as build failures.

## Test/Build Signals
A `CONFIG_CLK_MA35D1` build verifies the prototypes still match their definitions and call sites across the MA35D1 clock directory.
