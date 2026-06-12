# Research: sources/linux/drivers/clk/sunxi/clk-a10-mod1.c

## Purpose
This file implements the legacy A10 `mod1` clock as a mux-plus-gate composite clock registered from DT during early boot.

## Important APIs/Data Structures
- Register layout constants define the enable bit and mux field.
- `sun4i_mod1_clk_setup()` allocates `struct clk_mux` and `struct clk_gate`, fills parent names from DT, and registers a composite clock.
- `mod1_lock` protects gate and mux register access.

## Control Flow
- Early OF binding invokes `sun4i_mod1_clk_setup()` for matching DT nodes.
- The function maps the register, allocates component structs, reads the clock output name and up to four parents, sets mux/gate fields, registers the composite clock with `CLK_SET_RATE_PARENT`, and publishes it.
- Failure paths free allocations and unmap registers.

## Dependencies
- Linux clock-provider, MMIO, OF, OF-address, and slab helpers.

## Integration Points
- Matches `allwinner,sun4i-a10-mod1-clk`.
- Consumes parent clocks defined elsewhere in the legacy clock tree and exports the selected/gated module clock.

## Risks
- Parent count is whatever `of_clk_parent_fill()` returns up to four; malformed DT can yield a partially valid provider.
- This driver only muxes and gates; any rate semantics are inherited entirely from the selected parent.

## Test/Build Signals
- Build signal is clean compilation.
- Runtime signals are successful early provider registration and correct mux/gate behavior for the module clock.
