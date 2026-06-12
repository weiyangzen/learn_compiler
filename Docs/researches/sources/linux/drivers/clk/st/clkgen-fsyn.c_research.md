# Research: sources/linux/drivers/clk/st/clkgen-fsyn.c

## Purpose
This file implements ST quad-channel frequency synthesizer support. It models both the shared PLL/VCO portion and the four per-channel digital fsynth outputs, then creates OF clock providers for several QuadFS variants.

## Important APIs/Data Structures
`struct clkgen_quadfs_data` describes register fields, polarity, lock/reset capabilities, and formula callbacks. `struct st_clk_quadfs_pll` models the shared PLL clock, while `struct st_clk_quadfs_fsynth` models each channel. Key helpers include `st_clk_register_quadfs_pll()`, `st_clk_register_quadfs_fsynth()`, `quadfs_pll_*` ops, and `quadfs_*` channel ops.

## Control Flow
Probe is early-DT based, not platform-driver based. `st_of_quadfs_setup()` maps registers, finds the parent input clock, allocates a lock, registers the synthetic PLL clock, then creates up to four channel outputs with `st_of_create_quadfs_fsynths()`. Runtime operations calculate parameters, cache hardware values, program them on enable, and optionally wait for PLL lock.

## Dependencies
The file depends on `clkgen.h` field access macros, OF/MMIO helpers, generic clock-provider ops, and Linux timing/polling primitives. All supported register layouts are encoded as static `clkgen_quadfs_data` instances in this file.

## Integration Points
Integration occurs through `CLK_OF_DECLARE()` entries for `st,quadfs-pll`, `st,quadfs`, `st,quadfs-d0`, `st,quadfs-d2`, and `st,quadfs-d3`. Consumers either bind to the generated `.pll` parent clock or to the per-channel onecell outputs.

## Risks
Rate computation is algorithmic and easy to regress: invalid parameter search, bad standby polarity, or wrong register-field descriptions can generate silent rate errors. Because rate values are cached and replayed on enable, suspend/resume and parent enable ordering are explicit correctness concerns.

## Test/Build Signals
Useful signals are successful `CLK_OF_DECLARE()` registration, lock acquisition without timeout on PLL enable, accurate channel rates after set/recalc cycles, and correct output naming from either built-in tables or `clock-output-names`.
