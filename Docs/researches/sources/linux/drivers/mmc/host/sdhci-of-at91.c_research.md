# Research: sources/linux/drivers/mmc/host/sdhci-of-at91.c

## Purpose

This file implements the Atmel/Microchip AT91 SDMMC SDHCI platform driver for SAMA5D2 and SAM9X60-family controllers. It customizes clock/preset setup, force-card-detect handling, DDR signaling, calibration, runtime PM, and SoC-specific base-clock derivation.

## Important APIs and Data Structures

- `struct sdhci_at91_soc_data` selects platform data and whether the base clock is internally generated.
- `struct sdhci_at91_priv` stores SoC data, `hclock`, `gck`, `mainck`, restore state, and permanent calibration policy.
- `sdhci_at91_sama5d2_ops` overrides clock, bus width, reset, UHS signaling, and power callbacks.
- Key registers are `SDMMC_MC1R`, `SDMMC_CACR`, and `SDMMC_CALCR`.

## Control Flow

Probe selects SoC match data, initializes the host, acquires `baseclk`, `hclock`, and `multclk`, programs clocks and presets via `sdhci_at91_set_clks_presets()`, reads the optional `microchip,sdcal-inverted` property, parses MMC and SDHCI OF properties, enables runtime PM with autosuspend, marks HS200 broken, adds the host, adjusts removable-card detection policy, force-enables card detect when needed, and autosuspends.

Clock/preset setup enables `hclock`, reads capabilities, derives base clock and multiplier from `gck` and either `mainck` or an internal divider, temporarily unlocks capability writes through `SDMMC_CACR`, updates SDHCI capability registers, writes presets for SDR12/25/50/104 and DDR50, then enables `mainck` and `gck`.

Runtime suspend calls `sdhci_runtime_suspend_host()`, requests retune when needed, and disables all clocks. Runtime resume either restores clocks/presets after system suspend or reenables the three clocks directly, then calls `sdhci_runtime_resume_host()`. System suspend forces runtime suspend and marks restore needed.

Reset calls generic `sdhci_reset()`, restores force-card-detect for nonremovable or GPIO-CD setups, and optionally runs always-on calibration after full reset.

## Dependencies

The driver depends on clocks, delay/iopoll helpers, MMC slot GPIO helpers, runtime PM, OF matching, and SDHCI platform helpers. It uses `mmc_of_parse()`, `sdhci_get_of_property()`, `mmc_gpio_get_cd()`, `pm_runtime_*()`, and SDHCI runtime suspend/resume helpers.

## Integration Points

The OF match table binds `atmel,sama5d2-sdhci` and `microchip,sam9x60-sdhci`. Device tree supplies named clocks and standard MMC properties. Optional `microchip,sdcal-inverted` keeps analog calibration always on. Card-detect integration depends on nonremovable DT flags, GPIO CD, or polling fallback.

## Risks

Clock enable sequencing is manual and has several cleanup paths; failed probe after preset setup must disable all three clocks. `sdhci_at91_set_clks_presets()` calls `clk_prepare_enable()` without checking all return values at the end. HS200 is unconditionally marked broken. Runtime-suspended removable cards without GPIO CD cannot wake from controller IRQ, so polling is enabled. Force-card-detect must be restored after full resets or card enumeration can fail on boards without a usable SDMMC CD signal.

## Test and Build Signals

There is no in-file unit test. Build validation should cover both compatibles and runtime PM. Runtime signals include debug output for clock multiplier/base rates, calibration failure logs, clock enable errors, and card-detect behavior. Functional testing should include suspend/resume, removable and nonremovable cards, DDR52 signaling, preset-derived SDR modes, and `microchip,sdcal-inverted` boards.
