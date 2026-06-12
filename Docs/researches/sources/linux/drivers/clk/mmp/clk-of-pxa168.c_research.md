# Research: sources/linux/drivers/clk/mmp/clk-of-pxa168.c

## Purpose
- Provides early DT-based clock and reset initialization for the PXA168 SoC clock tree.

## Important APIs/Data Structures
- `struct pxa168_clk_unit` stores onecell clock data and MMIO bases for MPMU, APMU, and APBC.
- Static descriptor tables model fixed roots, fixed factors, UART factor clock, APB mux/gate clocks, AXI mux/divider/gate clocks, and reset cells.
- `pxa168_pll_init()`, `pxa168_apb_periph_clk_init()`, and `pxa168_axi_periph_clk_init()` partition the setup.

## Control Flow
- `pxa168_clk_init()` allocates state, maps the three register banks, initializes the provider with `mmp_clk_init()`, then registers root clocks, peripheral clocks, and resets.
- PLL setup publishes the fixed oscillators and PLL1 derivatives, then creates `uart_pll` from the MPMU UART PLL register.
- APB setup creates mux clocks first and gate clocks second so UART/SSP/PWM/timer leaf gates can use the mux outputs as parents.

## Dependencies
- Uses `dt-bindings/clock/marvell,pxa168.h`, plus the generic MMP helpers in `clk.h` and `reset.h`.

## Integration Points
- Registered through `CLK_OF_DECLARE(pxa168_clk, "marvell,pxa168-clock", ...)`.
- Exposes reset lines by mapping each APBC gate clock ID to bit `0x4` of the same register.

## Risks
- Cleanup on mapping failure leaks previously mapped regions in some error branches.
- Clock topology is descriptor-heavy; parent-name mistakes would not be caught at compile time.

## Test/Build Signals
- Build signal: boot-time clock provider, not a loadable platform driver.
- Runtime signal: prints explicit MMIO mapping errors and inherits per-clock failure logging from shared helpers.
