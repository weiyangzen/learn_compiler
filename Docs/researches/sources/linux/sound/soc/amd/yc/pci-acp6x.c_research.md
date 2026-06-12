# Research: sources/linux/sound/soc/amd/yc/pci-acp6x.c

## Purpose
This is the AMD Yellow Carp ACP6x PCI parent driver. It owns the ACP PCI function, powers and resets the hardware, creates child platform devices for PDM DMA, the generic DMIC codec, and the YC machine driver, and dispatches PDM DMA interrupts to ALSA.

## Important APIs and Data Structures
`struct acp6x_dev_data` stores the mapped ACP base, child resources, mode, and child platform devices. Important functions are `acp6x_power_on()`, `acp6x_reset()`, `acp6x_init()`, `acp6x_deinit()`, `acp6x_irq_handler()`, `snd_acp6x_probe()`, PM callbacks, and `snd_acp6x_remove()`. The PCI ID table matches AMD `ACP_DEVICE_ID` with multimedia class filtering.

## Control Flow
Probe rejects disabled ACP configurations via `snd_amd_acp_find_config()` and unsupported PCI revisions, enables PCI regions, maps BAR0, initializes ACP, reads `ACP_PIN_CONFIG`, and for PDM-capable/default modes registers three platform children. It then requests a shared PCI IRQ and enables runtime PM. The IRQ handler checks `ACP_EXTERNAL_INTR_STAT` for `PDM_DMA_STAT`, clears it, and calls `snd_pcm_period_elapsed()` on the PDM capture stream.

## Dependencies
It depends on Linux PCI, platform-device, IRQ, runtime PM, MMIO, and delay APIs plus `acp6x.h`. It also depends on child drivers binding to names `acp_yc_pdm_dma`, `dmic-codec`, and `acp_yc_mach`.

## Integration Points
This file is the root of the Yellow Carp stack. It supplies the MMIO resource consumed by `acp6x-pdm-dma.c` and creates the devices referenced by `acp6x-mach.c`.

## Risks
The source contains a duplicate `break` in the RPL reserved-pin path, harmless but noisy. IRQ handling assumes child device zero has bound and contains valid `pdm_dev_data`. Any mismatch in platform device names breaks the machine/card chain.

## Test and Build Signals
Build signals include successful PCI module compilation and ACP config symbol resolution. Runtime signals include ACP init/deinit success, three child devices on DMIC systems, period interrupts during capture, and clean runtime/system suspend-resume.
