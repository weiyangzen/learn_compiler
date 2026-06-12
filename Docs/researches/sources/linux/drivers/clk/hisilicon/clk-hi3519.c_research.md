# Research: sources/linux/drivers/clk/hisilicon/clk-hi3519.c

## Purpose
This file implements the Hi3519 clock/reset provider. It registers a small CRG clock tree made of fixed-rate roots, one mux, several gates, and an accompanying reset controller.

## Important APIs/Data Structures
- `struct hi3519_crg_data` stores `hisi_clock_data` plus `hisi_reset_controller`.
- Static tables `hi3519_fixed_rate_clks`, `hi3519_mux_clks`, and `hi3519_gate_clks` describe the full topology in this file.
- Main entry points are `hi3519_clk_register()`, `hi3519_clk_unregister()`, `hi3519_clk_probe()`, and `hi3519_clk_remove()`.

## Control Flow
- Probe allocates driver-private state, initializes resets with `hisi_reset_init()`, then registers fixed-rate clocks, muxes, gates, and the OF clock provider.
- Error handling unwinds registration in reverse order.
- Remove tears down resets and unregisters the provider and all clocks.

## Dependencies
- Depends on Hisilicon common helper APIs from `"clk.h"` and reset support from `"reset.h"`.
- Uses DT clock bindings from `hi3519-clock.h` and platform-driver/module APIs.

## Integration Points
- Exposes clock IDs and names for flash (`fmc`), UART, and SPI consumers under the `hisilicon,hi3519-crg` compatible.
- Couples reset-controller lifetime to the same CRG device as clock registration.

## Risks
- The tree is simple, but it relies on hard-coded fixed-rate roots rather than rate-programmable PLL models, so any mismatch with hardware assumptions is structural.
- Unregister paths must stay in reverse order to avoid dangling provider references.

## Test/Build Signals
- Build signals include successful linkage against Hisilicon helper and reset code.
- Runtime signals include successful `of_clk_add_provider()` registration, clean remove/unregister behavior, and working reset initialization during probe.
