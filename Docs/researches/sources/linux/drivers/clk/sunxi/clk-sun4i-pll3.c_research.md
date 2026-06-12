# Research: sources/linux/drivers/clk/sunxi/clk-sun4i-pll3.c

## Purpose
This file implements the legacy A10 PLL3 clock as a multiplier-plus-gate composite clock registered from DT during early boot.

## Important APIs/Data Structures
- Register constants define the gate bit and multiplier field.
- `sun4i_a10_pll3_setup()` allocates `struct clk_gate` and `struct clk_multiplier`, maps the register, and registers the composite clock.
- `sun4i_a10_pll3_lock` serializes register accesses.

## Control Flow
- Early OF init reads the output name and parent name, maps the register, allocates gate and multiplier components, registers the composite clock, and publishes it.
- Error paths unregister/free components and release the mapped resource region.

## Dependencies
- Linux clock-provider, MMIO, OF, OF-address, slab, and spinlock helpers.

## Integration Points
- Matches `allwinner,sun4i-a10-pll3-clk`.
- Provides a legacy PLL-style source clock to downstream display/audio clients in the old DT model.

## Risks
- The driver exposes only the raw multiplier and gate; any SoC-specific stabilization or special-rate handling must happen elsewhere.
- Like similar early OF drivers, all operational state is manually assembled from generic clock subcomponents.

## Test/Build Signals
- Build signal is successful composite-clock compilation.
- Runtime signals are successful early provider registration and correct multiplier-derived rates from PLL3.
