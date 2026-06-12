# Research: sources/linux/drivers/clk/st/clkgen-mux.c

## Purpose
This file provides a small DT-driven clock mux driver for ST clockgen blocks, currently specialized to the STiH407 A9 mux layout.

## Important APIs/Data Structures
`struct clkgen_mux_data` holds the register offset, shift, width, lock, and clock flags used to register a mux. `clkgen_mux_get_parents()` gathers parent names from DT, and `st_of_clkgen_mux_setup()` performs the actual registration through `clk_register_mux()`.

## Control Flow
At boot, `CLK_OF_DECLARE(clkgen_a9mux, "st,stih407-clkgen-a9-mux", ...)` calls `st_of_clkgen_a9_mux_setup()`. The setup function maps either the node register space or its parent register space for backward compatibility, resolves parents, registers the mux, and publishes a simple provider.

## Dependencies
It depends on OF clock-parent helpers, MMIO mapping, generic mux registration from the common clock framework, and the shared `clkgen_a9_lock` declared in `clkgen-pll.c` and exposed by `clkgen.h`.

## Integration Points
Integration is through the `st,stih407-clkgen-a9-mux` compatible and the returned provider from `of_clk_add_provider()`. The mux can propagate rate changes because it is registered with `CLK_SET_RATE_PARENT`.

## Risks
The implementation is simple, but backward-compatible register lookup means a malformed DT can map the wrong base. The file is also hard-coded to one mux descriptor, so expanding to new hardware requires explicit new data rather than DT-only changes.

## Test/Build Signals
Build success is straightforward. Runtime signals are successful provider creation, correct parent count extraction from DT, and parent switching that matches the configured shift/width without corrupting adjacent register bits.
