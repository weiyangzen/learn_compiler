# Research: sources/linux/sound/soc/amd/ps/ps-mach.c

## Purpose

`ps-mach.c` is a minimal ALSA SoC machine driver for Pink Sardine-style PDM-only systems. It binds the ACP PS PDM CPU DAI to the generic DMIC codec so the digital microphone capture path appears as an ASoC card.

## Important APIs/Data Structures

- `DRV_NAME` is `acp_ps_mach`, matching the platform device created by `pci-ps.c`.
- `SND_SOC_DAILINK_DEF()` declares CPU, codec, and platform endpoints: `acp_ps_pdm_dma.0` and `dmic-codec.0`.
- `acp63_dai_pdm[]` contains one capture-only DAI link named `acp63-dmic-capture`.
- `acp63_card` is the registered `struct snd_soc_card`.
- `acp63_probe()` attaches the card to the platform device and calls `devm_snd_soc_register_card()`.

## Control Flow

When the parent PCI driver creates `acp_ps_mach`, the platform driver probes, stores `acp63_card` as platform data, points the card at the platform device, sets card driver data to a currently unused machine pointer, and registers the card. ASoC then resolves the DAI link against the PDM DMA component and DMIC codec device.

## Dependencies

The file depends on ALSA SoC core, DAPM, PCM headers, platform driver registration, and `acp63.h`. Its runtime dependencies are the `acp_ps_pdm_dma.0` CPU/platform component and `dmic-codec.0` codec.

## Integration Points

The card is created only for the PDM-only path in `pci-ps.c`. It integrates with `ps-pdm-dma.c` through matching component names and with the generic `dmic-codec` platform device also created by the PCI parent.

## Risks

This driver has no dynamic topology or firmware parsing; endpoint names must match exactly. The unused `struct acp63_pdm *machine = NULL` means no board-specific state is currently carried. Any future codec naming change in the parent or PDM DMA driver would break card registration.

## Test/Build Signals

Build signals are successful registration of platform driver `acp_ps_mach` and resolution of ASoC link macros. Runtime signals include a card named `acp63`, one capture-only DMIC PCM, and `snd_soc_register_card(acp63)` succeeding during platform probe.
