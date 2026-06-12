# Research: sources/linux/drivers/clk/sunxi/clk-a10-hosc.c

## Purpose
This file implements the legacy A10 high-speed oscillator clock as a composite of a fixed-rate source and a gate bit.

## Important APIs/Data Structures
- `SUNXI_OSC24M_GATE` identifies the gate bit.
- `sun4i_osc_clk_setup()` allocates `struct clk_fixed_rate` and `struct clk_gate`, reads `clock-frequency`, maps the register, and registers a composite clock.
- `hosc_lock` serializes gate access.

## Control Flow
- Early OF registration calls `sun4i_osc_clk_setup()` on matching nodes.
- The function reads the fixed oscillator rate from DT, allocates the component structs, maps the gate register, registers a composite clock with only rate and gate stages, and publishes it through `of_clk_add_provider()`.
- Errors unwind only the heap allocations.

## Dependencies
- Linux clock-provider, OF, OF-address, and slab allocation helpers.

## Integration Points
- Matches `allwinner,sun4i-a10-osc-clk`.
- Provides a fundamental root clock to other legacy SUNXI clocks.

## Risks
- Register mapping uses `of_iomap()` without an explicit unmap on success, consistent with early-boot provider patterns but permanent by design.
- Failure to read `clock-frequency` causes an immediate return because the fixed-rate stage cannot be synthesized otherwise.

## Test/Build Signals
- Build signal is successful compilation and linkage.
- Runtime signals are successful root clock registration and correct fixed-rate reporting with gate control.
