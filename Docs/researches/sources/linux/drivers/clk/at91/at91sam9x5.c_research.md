# Research: sources/linux/drivers/clk/at91/at91sam9x5.c

## Purpose
This file is the shared PMC bootstrap for multiple AT91SAM9x5-derived SoCs (`sam9g15`, `sam9g25`, `sam9g35`, `sam9x25`, `sam9x35`). It defines the common clock tree, adds variant-specific peripheral extensions, and exposes a device-tree provider for each compatible.

## Important APIs/Data Structures
- `mck_characteristics` and `plla_characteristics` provide the common master-clock and PLLA capabilities used across all variants.
- `at91sam9x5_pcr_layout` selects the sam9x5 peripheral-control-register format for gated/rate-limited peripherals.
- `at91sam9x5_systemck[]` and `at91sam9x5_periphck[]` define the shared base inventory, while `at91sam9g15_periphck[]`, `at91sam9g25_periphck[]`, `at91sam9g35_periphck[]`, `at91sam9x25_periphck[]`, and `at91sam9x35_periphck[]` add variant-only IDs.
- `at91sam9x5_pmc_setup()` is the common implementation parameterized by `extra_pcks` and `has_lcdck`.

## Control Flow
- The generic setup path reads `slow_clk` and `main_xtal`, maps the PMC, and allocates a `pmc_data` table sized for the shared base topology.
- It registers `main_rc_osc`, `main_osc`, switchable `mainck`, `pllack`, `plladivck`, `utmick`, master clock stages, `usbck`, and `smdclk`.
- It creates two programmable clocks, then publishes all shared system clocks. For LCD-capable variants it conditionally adds an extra `lcdck` system clock on ID 3.
- Shared peripherals are registered through the sam9x5 PCR-backed peripheral helper, then the variant-specific `extra_pcks` table is applied on top.
- Thin wrapper functions for each compatible call the common setup with the right extra table and LCD flag, and each wrapper is registered by `CLK_OF_DECLARE`.

## Dependencies
- Common AT91 clock helpers from `clk-main.c`, `clk-pll.c`, `clk-plldiv.c`, `clk-utmi.c`, `clk-master.c`, `clk-smd.c`, `clk-programmable.c`, `clk-system.c`, and `clk-peripheral.c`.
- `pmc_pcr_lock` and `struct clk_pcr_layout` from `pmc.h`.
- OF and regmap setup helpers plus the `CLK_OF_DECLARE` early-init mechanism.
- PMC index definitions from `dt-bindings/clock/at91.h`.

## Integration Points
- This file is the per-SoC data source for the generic sam9x5 peripheral and SMD clock drivers.
- The variant-specific tables are the bridge between different SoC packages and a shared implementation body.
- The provider it installs is consumed uniformly through `of_clk_hw_pmc_get()`, so individual device drivers need not know which specific sam9x5 variant supplied the clock.
- `ddrck` remains critical, preserving bootloader DDR configuration, while optional `lcdck` support is integrated as a separate system clock rather than a peripheral gate.

## Risks
- The common `pmc_data_allocate(..., 31, 0, 2)` sizing assumes the highest peripheral IDs used by base plus variant tables stay within the allocated index space.
- Variant-specific arrays use sentinel entries and external flags rather than separate strongly typed structures; a missing sentinel or wrong `has_lcdck` value changes exported topology.
- The extra clocks are layered after the shared clocks, so overlapping IDs would silently overwrite provider slots.
- This file uses both system-clock and peripheral-clock paths for display-related clocks (`lcdck` vs `lcdc_clk`), which makes parent/ID mistakes easy to introduce.

## Test/Build Signals
- Build signal: all five `CLK_OF_DECLARE()` registrations must compile against their shared helper and table definitions.
- Boot signal: any matching compatible should install a provider early enough for timer, serial, and MMC consumers.
- Runtime signal: base clocks like `mainck`, `usbck`, `smdclk`, and `masterck_div` should exist on every variant, while variant-only peripheral clocks should appear only for the selected compatible.
- Failure signal: constructor errors during shared setup prevent provider publication for the entire variant.
