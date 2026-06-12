# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh71x0.h

## Purpose
This header defines the compact register encoding and descriptor macros used by all JH71X0-family clock drivers in this subset.

## Important APIs/Data Structures
It defines register-field constants such as `JH71X0_CLK_ENABLE`, `JH71X0_CLK_MUX_MASK`, and divider/fraction masks. `struct jh71x0_clk_data` is the static descriptor format used in SoC tables. The macro family `JH71X0_GATE`, `JH71X0__DIV`, `JH71X0_GDIV`, `JH71X0_FDIV`, `JH71X0__MUX`, `JH71X0_GMUX`, `JH71X0_MDIV`, `JH71X0__GMD`, and `JH71X0__INV` generates those descriptors. Runtime structures are `struct jh71x0_clk` and `struct jh71x0_clk_priv`.

## Control Flow
There is no standalone runtime flow. The header encodes how SoC-specific tables describe a clock and what metadata `starfive_jh71x0_clk_ops()` later interprets.

## Dependencies
It depends on Linux bit macros, clock-provider types, device types, and spinlocks. It also declares the shared helper entry points implemented in `clk-starfive-jh71x0.c`.

## Integration Points
Every StarFive clock source in this subset includes this header. It is the contract between static topology tables and the shared runtime helper layer.

## Risks
The design compresses multiple semantics into the `max` field, which keeps tables concise but makes the encoding fragile. A macro change can silently alter the chosen `clk_ops`, maximum divider, or parent count for many clocks at once.

## Test/Build Signals
The main signals are successful compilation of all StarFive drivers and correct runtime interpretation of descriptor tables. Regressions typically surface as wrong ops selection, wrong parent count, or divider limits that do not match hardware.
