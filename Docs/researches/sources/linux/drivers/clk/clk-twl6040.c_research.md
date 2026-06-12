# Research: sources/linux/drivers/clk/clk-twl6040.c

## Purpose
This driver exposes the TWL6040 McPDM functional clock (`pdmclk`) as a Linux clock. It powers the audio IC on demand, applies an erratum workaround that resets both PLLs, and reports the live system-clock rate from the TWL6040 core.

## Important APIs and data structures
- `struct twl6040_pdmclk` stores the parent `struct twl6040 *`, device pointer, exported `clk_hw`, and a software `enabled` flag.
- `twl6040_pdmclk_reset_one_clock()` and `twl6040_pdmclk_quirk_reset_clocks()` implement the TWL6040A2 erratum workaround by pulsing HPPLL and LPPLL reset bits.
- `twl6040_pdmclk_ops` provide prepare, unprepare, is_prepared, and recalc-rate methods.

## Control flow
- `twl6040_pdmclk_probe()` retrieves the parent TWL6040 driver data, allocates state, registers the `pdmclk` hardware clock, stores driver data, and exports a simple OF clock provider.
- `twl6040_pdmclk_prepare()` powers the TWL6040 on with `twl6040_power()`, applies the double-PLL reset workaround, marks the software state enabled, and powers the device back off if any step fails.
- `twl6040_pdmclk_unprepare()` powers the device off and clears the enabled flag only if power-down succeeds.
- `twl6040_pdmclk_recalc_rate()` delegates to `twl6040_get_sysclk()` so the reported rate tracks the current TWL6040 system-clock choice rather than a cached constant.

## Dependencies
- Linux common clock framework and simple OF clock provider registration.
- TWL6040 MFD/core APIs for power control, bit set/clear, and system-clock query.
- Platform-device binding against the TWL6040 parent.

## Integration points
- Platform driver name and module alias are `twl6040-pdmclk`.
- The OF provider exports exactly one clock named `pdmclk`.
- Probe expects the parent device to have published `struct twl6040 *` as driver data.

## Risks
- The `enabled` state is software-tracked rather than read back from hardware, so external power-state changes could desynchronize `is_prepared()`.
- Prepare depends on an erratum-specific reset sequence; skipping or changing it risks broken PDM clock generation on affected silicon and temperatures.
- Unprepare ignores power-off failures beyond leaving `enabled` unchanged, so consumers can see a partially failed shutdown.

## Test/build signals
- Entry is `module_platform_driver(twl6040_pdmclk_driver)`.
- Operational success is simple: power-up succeeds, the quirk reset sequence completes, and the OF provider registers.
- The file has no selftests; probe and runtime error logs are the main diagnostics.
