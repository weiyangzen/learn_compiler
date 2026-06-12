# Research: sources/linux/drivers/mmc/host/sdhci-npcm.c

## Purpose

This file implements a compact SDHCI platform driver for Nuvoton NPCM SDHC controllers. It mainly supplies SoC-specific quirk data for NPCM7xx and NPCM8xx devices and relies on generic SDHCI platform helpers for most behavior.

## Important APIs and Data Structures

- `npcm7xx_sdhci_pdata` uses `SDHCI_QUIRK_DELAY_AFTER_POWER` plus `SDHCI_QUIRK2_STOP_WITH_TC` and `SDHCI_QUIRK2_NO_1_8_V`.
- `npcm8xx_sdhci_pdata` uses the same power-delay and transfer-complete stop quirk but allows 1.8 V support.
- `npcm_sdhci_of_match` maps `nuvoton,npcm750-sdhci` and `nuvoton,npcm845-sdhci` to the correct platform data.
- `npcm_sdhci_probe()` is the only custom lifecycle function.

## Control Flow

Probe retrieves match data, initializes the host through `sdhci_pltfm_init()`, obtains and enables an optional unnamed clock with `devm_clk_get_optional_enabled()`, reads `SDHCI_CAPABILITIES`, adds `MMC_CAP_8_BIT_DATA` when the hardware reports `SDHCI_CAN_DO_8BIT`, parses MMC device-tree properties, and registers the host with `sdhci_add_host()`.

Remove is delegated to `sdhci_pltfm_remove()`. Power management is delegated to `sdhci_pltfm_pmops`.

## Dependencies

The driver depends on Linux clock, IO, module, OF matching, MMC host constants, and `sdhci-pltfm.h`. It calls generic helpers for platform initialization, OF parsing, host registration, PM, and removal.

## Integration Points

The driver binds through OF compatible strings only. The device tree can provide the controller resource, IRQ, optional clock, and standard MMC properties parsed by `mmc_of_parse()`. It integrates with the SDHCI core entirely through `sdhci_pltfm_data` quirks; there are no custom `sdhci_ops`.

## Risks

The probe error paths after `sdhci_pltfm_init()` return directly on optional-clock or `mmc_of_parse()` failure without an explicit `sdhci_pltfm_free()` call in this file. NPCM7xx hard-disables 1.8 V through `SDHCI_QUIRK2_NO_1_8_V`; incorrect compatible matching could hide valid UHS modes. Capability augmentation only adds 8-bit data from the raw SDHCI capability register and otherwise trusts the generic parser.

## Test and Build Signals

There is no in-file test. Build validation is mostly compile/link coverage against SDHCI platform helpers. Runtime smoke testing should confirm probe for both compatible strings, optional-clock absence/presence, 8-bit capability detection, and generic runtime/system PM through `sdhci_pltfm_pmops`.
