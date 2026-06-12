# Research: sources/linux/drivers/clk/hisilicon/clk-hip04.c

## Purpose
Provides a minimal HiP04 clock driver exposing only a few fixed-rate roots required by the SoC.

## Important APIs/Data Structures
Contains one `hip04_fixed_rate_clks` array and a single `hip04_clk_init()` routine. Uses `struct hisi_clock_data` and `hisi_clk_register_fixed_rate()` from the shared helper layer.

## Control Flow
The `CLK_OF_DECLARE` hook maps `hisilicon,hip04-clock` to `hip04_clk_init()`. That function allocates clock storage with `hisi_clk_init()` and registers the three fixed-rate clocks before leaving the onecell provider active.

## Dependencies
Depends on `clk.h`, Linux OF iomap/provider support, and `dt-bindings/clock/hip04-clock.h` for index assignments.

## Integration Points
Board DTs using the HiP04 compatible consume these three root clocks through the OF onecell provider.

## Risks
There is no cleanup path because the driver is early-init only; mistakes in the small fixed-rate table directly affect all consumers. The implementation is intentionally narrow, so any missing derived clocks must be provided elsewhere.

## Test/Build Signals
Runtime signal is simply successful early registration of the fixed-rate provider with no shared-helper errors. There is no module or platform-driver probe path.
