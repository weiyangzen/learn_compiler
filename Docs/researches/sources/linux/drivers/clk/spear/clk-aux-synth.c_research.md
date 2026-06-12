# Research: sources/linux/drivers/clk/spear/clk-aux-synth.c

## Purpose
This file implements the SPEAr auxiliary synthesizer clock type, which derives output rates from `eq`, `xscale`, and `yscale` fields in a control register. It provides both the synthesizer clock itself and an optional gate clock layered on top of the same register.

## Important APIs/Data Structures
`clk_register_aux()` is the public constructor, and `clk_aux_ops` is the associated `clk_ops` table. Runtime state is stored in `struct clk_aux`, driven by `struct aux_clk_masks` and `struct aux_rate_tbl`, with `default_aux_masks` providing the standard bit layout.

## Control Flow
`determine_rate` uses the common helper `clk_round_rate_index()` plus `aux_calc_rate()` to choose the nearest table entry, `recalc_rate` reads the current register fields and reconstructs the active rate, and `set_rate` writes the chosen `eq/xscale/yscale` tuple under an optional spinlock. Registration allocates the synthesizer object, registers it, and optionally registers a companion gate clock on the enable bit.

## Dependencies
The file depends on Linux clock-provider APIs, I/O accessors, dynamic allocation, and the shared SPEAr declarations in `clk.h`. It also relies on the generic rounding helper in `clk.c`.

## Integration Points
`spear1310_clock.c` and `spear1340_clock.c` use `clk_register_aux()` for UART, SDHCI, CFXD, C3, GMAC, ADC, and I2S-related synthesizers. The optional gate-clock output is important because many SPEAr peripherals expose both a synthesizer programming block and a separate consumer-visible gate.

## Risks
Rate calculations intentionally scale by `10000`, which limits precision to roughly 10 KHz; that is acceptable for many peripheral clocks but should be remembered when comparing against ideal values. Error handling is also mixed: argument validation returns `ERR_PTR`, but later registration failure falls back to `NULL`, which forces callers to treat both forms as failure.

## Test/Build Signals
Successful compilation and clean `clk_register_aux()` registration are the basic build/runtime signals. Functional signals include correct derived rates in `/sys/kernel/debug/clk` and working UART, GMAC, or audio peripherals that consume auxiliary synthesizer outputs.
