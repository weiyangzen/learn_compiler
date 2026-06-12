# Research: sources/linux/drivers/clk/spear/clk-frac-synth.c

## Purpose
This file implements the SPEAr fractional synthesizer clock, where output frequency is derived from a 17-bit division factor stored in hardware. It provides the common-clock-framework glue for selecting table-backed fractional divisors and reporting the resulting rate.

## Important APIs/Data Structures
`clk_register_frac()` is the constructor, and `clk_frac_ops` exposes `recalc_rate`, `determine_rate`, and `set_rate`. Runtime state is held in `struct clk_frac`, driven by an array of `struct frac_rate_tbl` entries and an optional spinlock.

## Control Flow
`frac_calc_rate()` computes the output for a particular table entry, `determine_rate` chooses the nearest entry through `clk_round_rate_index()`, `recalc_rate` reads the currently programmed 17-bit divider from the register, and `set_rate` writes the chosen divider back. Scaling by `10000` and shifting by 14 bits keep the arithmetic in integer math while preserving enough precision for display and synth clocks.

## Dependencies
The file depends on Linux clock-provider primitives, I/O accessors, allocation helpers, and the shared SPEAr declarations in `clk.h`. It also uses the common rounding helper from `clk.c`.

## Integration Points
The SPEAr SoC files use fractional synthesizers for CLCD, AMBA/system synthesis, and general-purpose generated clocks. These clocks then become parents for CPU, AHB, GPU, SPDIF, and other higher-level clock choices.

## Risks
A programmed divider value of zero makes `recalc_rate` return zero, so invalid hardware state is exposed directly rather than corrected. Like `clk-aux-synth.c`, constructor error handling is inconsistent: early validation returns `ERR_PTR`, but a later registration failure returns `NULL`.

## Test/Build Signals
Build success requires that `clk_register_frac()` resolves and that SoC files compile with valid `frac_rate_tbl` definitions. Runtime signals include correct synthesized rates for CLCD or system clocks and the absence of zero-rate outputs caused by invalid divider programming.
