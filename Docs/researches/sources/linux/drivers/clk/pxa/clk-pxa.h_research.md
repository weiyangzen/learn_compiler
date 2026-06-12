# Research: sources/linux/drivers/clk/pxa/clk-pxa.h

## Purpose
Shared local header for the PXA clock directory, defining the descriptor formats and helper macros used to declare PXA composite and CKEN clocks.

## Important APIs/Data Structures
- Macros `PARENTS`, `MUX_RO_RATE_RO_OPS`, `RATE_RO_OPS`, `RATE_OPS`, and `MUX_OPS` generate compact composite-clock boilerplate for SoC-specific files.
- `struct desc_clk_cken` describes one CKEN peripheral clock, including parent names, low-power and high-power factors, gate position, and an optional low-power-state callback.
- `PXA_CKEN` and `PXA_CKEN_1RATE` help author CKEN tables with consistent wiring.
- `struct pxa2xx_freq` stores supported CPU PLL operating points used by the rate-change helpers.
- Declares shared functions like `clk_pxa_cken_init()`, `pxa2xx_core_turbo_switch()`, `pxa2xx_cpll_change()`, and `pxa2xx_determine_rate()`.

## Control Flow
The header itself has no runtime flow. It standardizes how SoC-specific sources describe their clocks and how they invoke the common helper layer.

## Dependencies
Depends on the common clock framework and the implementation in `clk-pxa.c`. The macros are tightly coupled to how composite clocks are assembled there.

## Integration Points
Included by `clk-pxa.c`, `clk-pxa25x.c`, and `clk-pxa27x.c`, and forms the contract for the per-SoC CKEN tables and dynamic CPU-frequency tables.

## Risks
The macro-generated code hides a fair amount of composite-clock wiring, so flag or parent-order mistakes can be hard to spot during review. Because `struct desc_clk_cken` embeds low-power and high-power factors, callers must keep those semantics synchronized with the actual hardware power-state behavior.

## Test/Build Signals
A build that includes both PXA25x and PXA27x paths validates the macros, descriptors, and helper declarations against multiple use sites.
