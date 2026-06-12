# Research: sources/linux/drivers/clk/ingenic/jz4780-cgu.c

## Purpose
This file is the largest Ingenic SoC-specific clock description in the set. It models the JZ4780’s four PLLs, deep mux/divider hierarchy, USB OTG PHY clocking, secondary-core power-up clock, and dozens of peripheral gates, exposing a broad SoC clock topology through the generic CGU engine.

## Important APIs and data structures
- `jz4780_cgu_clocks[]` is the master descriptor table keyed by the JZ4780 binding IDs.
- Custom OTG PHY ops: `jz4780_otg_phy_recalc_rate()`, `..._determine_rate()`, `..._set_rate()`, `..._enable()`, `..._disable()`, `..._is_enabled()`.
- `jz4780_core1_enable()` implements custom bring-up for the second CPU core by clearing power-down and ungating `CLKGR1_CORE1`, then polling `LCR_SCPUS`.
- `pll_od_encoding[]` and the `DEF_PLL` macro compress repeated PLL metadata.

## Control flow
- DT init on `ingenic,jz4780-cgu` calls `jz4780_cgu_init()`, which maps the CGU and registers all clocks through the shared engine.
- Most clocks follow generic mux/divider/gate logic from `cgu.c`.
- `otg_phy` and `core1` are registered as `CGU_CLK_CUSTOM`, so the shared engine uses their custom ops instead of generic ops.
- After successful registration, the file enables suspend/resume integration through `ingenic_cgu_register_syscore()`.

## Dependencies
- Shared Ingenic CGU engine and PM helper.
- JZ4780 clock binding header.
- MMIO polling helpers for `core1` power-up confirmation.

## Integration points
- Compatible string: `ingenic,jz4780-cgu`.
- The OTG PHY logic reaches beyond plain CGU clock bits into USB PHY configuration registers and selectable reference clock divisors.
- The `core1` clock is really a control surface for CPU1 power sequencing rather than a normal rate-bearing clock.

## Risks
- The clock model mixes true clocks with power-control abstractions like `core1`, so consumers must treat some “clocks” as enable-only control channels.
- OTG PHY reference-rate selection is quantized to 12/19.2/24/48 MHz and ignores arbitrary requests.
- The file’s size and sparse parent maps create a high maintenance burden; index mistakes would be difficult to spot visually.

## Test/build signals
- Build signal is successful compilation of the large table and custom ops against the shared CGU API.
- Runtime signal is robust provider registration, working USB PHY enable/rate selection, and successful CPU1 power-up without timeout.
- Good functional coverage comes from exercising DDR/VPU/GPU divider paths, MSC clocks, HDMI, and RTC muxing.
