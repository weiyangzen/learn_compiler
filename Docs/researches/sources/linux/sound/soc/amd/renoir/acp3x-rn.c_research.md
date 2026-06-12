# Research: sources/linux/sound/soc/amd/renoir/acp3x-rn.c

## Purpose

`acp3x-rn.c` is the Renoir DMIC machine driver. It creates a simple ASoC card that connects the Renoir PDM DMA CPU/platform component to the generic DMIC codec for capture-only microphone audio.

## Important APIs/Data Structures

- `DRV_NAME` is `acp_pdm_mach`.
- DAI link definitions reference CPU/platform `acp_rn_pdm_dma.0` and codec `dmic-codec.0` / `dmic-hifi`.
- `acp_dai_pdm[]` contains one capture-only link named `acp3x-dmic-capture`.
- `acp_card` is the ASoC card named `acp`.
- `acp_probe()` registers the card with `devm_snd_soc_register_card()`.

## Control Flow

When the Renoir PCI parent creates `acp_pdm_mach`, this platform driver probes, assigns the static card to the platform device, sets a currently unused machine-driver data pointer, and registers the card. ASoC then resolves the single capture DAI link against the PDM DMA platform component and DMIC codec.

## Dependencies

The file depends on ALSA SoC, DAPM, PCM headers, platform driver registration, and `rn_acp3x.h`. Runtime binding depends on the parent-created `acp_rn_pdm_dma.0` and `dmic-codec.0` devices.

## Integration Points

`rn-pci-acp3x.c` creates this machine platform device after DMIC presence checks. `acp3x-pdm-dma.c` provides the CPU/platform endpoint used by the DAI link.

## Risks

The card is static and has no DMI/ACPI-specific routing; it assumes the generic DMIC codec and PDM DMA names are present. The local `struct acp_pdm *machine = NULL` means no per-board state is carried. Missing machine-driver config leaves the parent-created platform device unbound.

## Test/Build Signals

Build signals include platform alias `acp_pdm_mach` and a single ASoC card definition. Runtime signals are successful registration of card `acp`, creation of one capture-only DMIC PCM, and no DAI-link resolution errors for `acp_rn_pdm_dma.0` or `dmic-codec.0`.
