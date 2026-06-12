# Research: sources/linux/sound/soc/amd/yc/acp6x-mach.c

## Purpose
This is the AMD Yellow Carp machine driver for DMIC capture. It declares a simple one-link ASoC card that connects the ACP6x PDM DMA CPU DAI to the generic `dmic-codec` and decides whether to expose the card based on ACPI firmware properties or DMI quirks.

## Important APIs and Data Structures
The key data structures are `acp6x_dai_pdm`, `acp6x_card`, and `yc_acp_quirk_table`. `SND_SOC_DAILINK_DEF` creates CPU, codec, and platform components for `acp_yc_pdm_dma.0` and `dmic-codec.0`. The only functional entry point is `acp6x_probe()`, registered through `platform_driver acp6x_mach_driver`.

## Control Flow
Probe reads `AcpDmicConnected` from the parent ACPI companion, evaluates `_WOV`, and rejects the device if firmware explicitly disables wake-on-voice. If ACPI indicates a connected DMIC or a DMI table entry matches, it stores the card pointer, sets `acp6x_card.dev`, and calls `devm_snd_soc_register_card()`.

## Dependencies
The file depends on ASoC core card/link APIs, ACPI property and method evaluation, DMI matching, and platform devices created by the ACP6x PCI driver. It includes `acp6x.h` for `DRV_NAME`-adjacent constants and shared definitions.

## Integration Points
It binds to the `acp_yc_mach` platform device created by `pci-acp6x.c`. The card link expects `acp_yc_pdm_dma.0` from `acp6x-pdm-dma.c` and `dmic-codec.0` from the generic DMIC codec platform device.

## Risks
Card enablement depends on firmware quality and a large DMI allowlist, so unsupported machines with valid DMIC wiring may be skipped. `struct acp6x_pdm *machine` is initialized to `NULL` and stored as card drvdata, so future code must not assume meaningful machine-private state without adding allocation.

## Test and Build Signals
Build signals include successful resolution of ACPI, DMI, ASoC, and platform driver symbols. Runtime signals are an `acp6x` card appearing only on ACPI/DMI-approved systems, a `DMIC capture` PCM, and clean `snd_soc_register_card()` success or `-ENODEV` on unsupported systems.
