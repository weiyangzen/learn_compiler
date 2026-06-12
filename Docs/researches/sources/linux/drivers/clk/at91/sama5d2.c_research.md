# Research: sources/linux/drivers/clk/at91/sama5d2.c

## Purpose
This file bootstraps the SAMA5D2 PMC clock tree. It combines classic main/PLLA/master logic with SAMA5D2-specific audio PLLs, H32MX, generated clocks, I2S muxes, and split peripheral domains for full 32-bit and H32MX-sourced peripherals.

## Important APIs/Data Structures
- `plla_characteristics` describes the SAMA5D2 PLLA range used by the classic PLL driver.
- `sama5d2_pcr_layout` and `sama5d2_programmable_layout` configure the common PCR-backed and programmable-clock drivers for this SoC.
- `sama5d2_systemck[]`, `sama5d2_periphck[]`, `sama5d2_periph32ck[]`, and `sama5d2_gck[]` are the key SoC inventory tables, including per-clock ranges and generated-clock changeable-parent IDs.
- `sama5d2_pmc_setup()` is the entry point registered through `CLK_OF_DECLARE`.

## Control Flow
- The setup function resolves `slow_clk` and `main_xtal`, maps the PMC, allocates `pmc_data`, and registers `main_rc_osc`, `main_osc`, and `mainck`.
- It registers `pllack` and `plladivck`, then adds the dedicated audio PLL FRAC/PAD/PMC clocks and stores the exported pad/PMC outputs in core provider slots.
- It looks up the optional SFR regmap, registers `utmick`, builds `masterck_pres`, `masterck_div`, and `h32mxck`, then adds a multi-parent `usbck`.
- Three programmable clocks are created, then system clocks, regular PCR-backed peripherals, H32MX-backed 32-bit peripherals, generated clocks, and optionally two SFR-backed I2S mux clocks.
- Finally it publishes the provider, or frees the `pmc_data` object on failure.

## Dependencies
- Classic PLL implementation from `clk-pll.c` plus audio PLL support from `clk-audio-pll.c`.
- Main/master/H32MX/USB/generated/system/peripheral/I2S-mux drivers.
- Optional SFR syscon lookup by compatible string for UTMI trimming and I2S mux support.
- PMC helper APIs from `pmc.h` and clock IDs from `dt-bindings/clock/at91.h`.

## Integration Points
- This file is the main integration point for the SAMA5D2-specific audio clocking story: generated clocks for I2S/class-D can nominate the audio PLL PMC output as a changeable parent.
- H32MX is used as a distinct parent for a subset of peripherals, reflecting the SoC’s split bus-frequency domains.
- Optional SFR availability changes the exported topology by enabling I2S mux clocks on top of I2S peripheral and generated clocks.
- Provider publication lets all device-tree consumers request clocks through a unified PMC type/index interface.

## Risks
- This is one of the densest SoC setup files: it mixes old and new clock models, optional SFR integration, multiple peripheral domains, and audio-specific changeable parents.
- Some generated clocks are allowed to retune parent slot 5 (`audiopll_pmcck`), so audio consumers can affect a shared parent source if coordination is poor.
- Missing or unavailable SFR regmaps degrade functionality rather than hard-failing until a clock actually requires that block.
- The provider allocation count depends on the highest IDs in several sparse tables, so table drift can create indexing bugs.

## Test/Build Signals
- Build signal: successful compile confirms that all specialized constructors referenced here are enabled and prototype-compatible.
- Boot signal: `CLK_OF_DECLARE(sama5d2_pmc, "atmel,sama5d2-pmc", ...)` must complete before clock consumers probe.
- Runtime signal: the provider should expose audio PLL outputs, `h32mxck`, generated clocks, and optional I2S mux clocks in addition to the base PMC tree.
- Failure signal: any constructor error aborts provider publication; optional SFR lookup failure only suppresses features that depend on that regmap.
