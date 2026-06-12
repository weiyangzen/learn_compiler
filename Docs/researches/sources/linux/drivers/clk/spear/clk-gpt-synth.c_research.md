# Research: sources/linux/drivers/clk/spear/clk-gpt-synth.c

## Purpose
This file implements the SPEAr general-purpose timer synthesizer clock, whose output rate is controlled by programmable `mscale` and `nscale` fields. It adapts that hardware-specific divider formula into standard Linux clock operations.

## Important APIs/Data Structures
`clk_register_gpt()` is the constructor and `clk_gpt_ops` is the associated ops table. Runtime metadata lives in `struct clk_gpt` and its `struct gpt_rate_tbl` array, while `GPT_MSCALE_MASK`, `GPT_NSCALE_SHIFT`, and `GPT_NSCALE_MASK` define the hardware field layout.

## Control Flow
`gpt_calc_rate()` computes a table entry's output as `Fin / ((2^(N+1)) * (M+1))`, `determine_rate` selects the best table index, `recalc_rate` reads the programmed values from the register and rebuilds the current divisor, and `set_rate` writes the selected `mscale` and `nscale` fields under an optional spinlock.

## Dependencies
The implementation depends on Linux clock-provider support, register I/O, allocation helpers, and the shared declarations in `clk.h`. It also depends on `clk_round_rate_index()` from `clk.c`.

## Integration Points
The large SPEAr topology files do not instantiate `clk_register_gpt()` directly in the listed subset; instead they select GPT parents with generic muxes and gates. This helper still belongs to the shared toolkit for SPEAr timer synthesizer blocks and can be used by other SPEAr variants.

## Risks
The implementation assumes table order is compatible with the generic rounding helper's monotonic search. Like the other SPEAr helper constructors, it returns `ERR_PTR` for bad arguments but `NULL` after a later registration failure, which complicates caller-side error handling.

## Test/Build Signals
Successful compilation, registration, and correct timer frequencies are the main signals. When used, negative signals would include timer drift, unexpected zero rates from bad register contents, or registration failures reported by `clk register failed`.
