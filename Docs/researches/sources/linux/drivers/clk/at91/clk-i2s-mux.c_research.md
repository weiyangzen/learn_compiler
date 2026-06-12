# Research: sources/linux/drivers/clk/at91/clk-i2s-mux.c

## Purpose
This file implements a tiny SFR-backed parent mux for I2S buses. It lets each I2S instance choose between two clock sources, typically the peripheral clock and a generated clock.

## Important APIs/Data Structures
- `struct clk_i2s_mux` stores the SFR regmap and the per-bus selector bit position.
- `clk_i2s_mux_get_parent()` and `clk_i2s_mux_set_parent()` map directly to `AT91_SFR_I2SCLKSEL`.
- `clk_i2s_mux_ops` delegates rate determination to `__clk_mux_determine_rate`.
- `at91_clk_i2s_mux_register()` is the sole constructor.

## Control Flow
- `get_parent()` reads `AT91_SFR_I2SCLKSEL` and extracts the single bit corresponding to `bus_id`.
- `set_parent()` writes only that bit, selecting parent index 0 or 1 for the addressed I2S bus.
- The clock does not implement its own rate calculation; it relies on the common mux helper to forward rate queries to the selected parent.
- Registration allocates the clock object, records the bus ID/regmap, and registers a parented mux clock with the framework.

## Dependencies
- SFR register definitions from `<soc/at91/atmel-sfr.h>`.
- Linux common clock mux helpers and regmap APIs.
- SoC setup files such as `sama5d2.c` that only create these muxes when the SFR regmap is available.

## Integration Points
- Bridges PMC-created source clocks like `i2s0_clk` and `i2s0_gclk` into a single consumer-facing mux clock.
- Depends on the SFR syscon rather than the PMC regmap, so it is one of the few clock drivers in this directory spanning two hardware register blocks.
- Can also be instantiated through the legacy DT compatibility path for old bindings.

## Risks
- `bus_id` is used as a raw bit index; a wrong ID silently controls a different I2S selector bit.
- There is no explicit validation that `num_parents` is two even though the hardware selector is one bit wide.
- Because rate selection is delegated to the selected parent, any parent-tree misconfiguration shows up here as unexpected mux behavior rather than local errors.

## Test/Build Signals
- Build signal: successful compile requires SFR clock-select definitions and common mux support.
- Runtime signal: toggling the mux should flip only the relevant `AT91_SFR_I2SCLKSEL` bit and change the effective parent seen by consumers.
- Integration signal: I2S consumers should be able to switch between peripheral and generated audio clock paths without changing the rest of the PMC tree.
- Failure signal: an invalid bus wiring in SoC setup will not fail loudly at registration time, so parent readback is the main diagnostic.
