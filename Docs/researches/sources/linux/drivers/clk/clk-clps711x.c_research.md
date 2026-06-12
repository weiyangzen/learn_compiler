# Research: sources/linux/drivers/clk/clk-clps711x.c

## Purpose
Builds the early boot clock tree for CLPS711X/EP7209-class hardware directly from syscon registers and publishes a onecell provider via `CLK_OF_DECLARE`.

## Important APIs/data structures
- `struct clps711x_clk` contains a shared lock and `clk_hw_onecell_data`.
- Static divider tables describe SPI and timer divider encodings.
- The implementation relies heavily on `clk_hw_register_fixed_rate()`, `clk_hw_register_divider_table()`, and `clk_hw_register_fixed_factor()`.

## Control flow
- `clps711x_clk_init_dt()` reads optional `startup-frequency`, maps registers, allocates a flexible onecell container, and derives PLL, CPU, bus, timer, PWM, and SPI source rates from the hardware state.
- It also programs timer mode bits in `SYSCON1` before registering timer divider clocks.
- The function registers all clock hardware objects, logs any failed slot, sets `clk_data.num`, and finally exposes the provider with `of_clk_add_hw_provider()`.

## Dependencies
- Direct MMIO access through `of_iomap()` and `readl()/writel()`.
- CLPS711X syscon register definitions from `linux/mfd/syscon/clps711x.h`.
- Clock ID bindings from `dt-bindings/clock/clps711x-clock.h`.

## Integration points
- Runs from `CLK_OF_DECLARE(clps711x, "cirrus,ep7209-clk", ...)`, so it is available before normal platform drivers probe.
- Exposes named clocks such as `cpu`, `bus`, `spi`, `timer1`, and `uart` to other CLPS711X subsystems.

## Risks
- Uses `BUG_ON()` and `WARN_ON()` during early init, so invalid DT or mapping failures are fatal rather than recoverable.
- The driver computes rates from boot-time register state and never updates them again, which is correct for this hardware style but assumes no later firmware reconfiguration.
- Registration failures are logged slot-by-slot but do not abort provider publication, so consumers may later observe missing clocks.

## Test/build signals
- No dedicated tests exist here.
- Build/runtime signal is the `CLK_OF_DECLARE` hook and successful early onecell provider registration.
