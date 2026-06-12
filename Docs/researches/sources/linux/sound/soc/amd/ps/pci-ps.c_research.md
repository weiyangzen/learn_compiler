# Research: sources/linux/sound/soc/amd/ps/pci-ps.c

## Purpose

`pci-ps.c` is the common PCI parent driver for AMD Pink Sardine and later ACP6.3/ACP7.x audio blocks. It owns PCI enablement, ACP MMIO mapping, top-level interrupt dispatch, ACP revision selection, child platform-device creation for PDM and SoundWire DMA, and runtime/system PM handoff.

## Important APIs/Data Structures

- `snd_acp63_probe()` and `snd_acp63_remove()` are the PCI driver entry/exit paths.
- `acp63_irq_handler()` handles SDW manager, SDW DMA, PDM DMA, ACP error, and ACP7.x wake/PME status bits.
- `check_and_handle_sdw_dma_irq()` maps ACP interrupt threshold bits to per-stream interrupt flags in `struct acp63_dev_data`.
- SoundWire helpers include `acp_scan_sdw_devices()`, `amd_sdw_probe()`, `amd_sdw_exit()`, and `acp63_sdw_machine_select()`.
- Platform-device helpers register `acp_ps_pdm_dma`, `dmic-codec`, `amd_ps_sdw_dma`, and selected machine drivers.

## Control Flow

Probe rejects non-legacy ACP configurations, filters PCI revisions, enables the PCI device, requests regions, maps BAR0, initializes `acp63_dev_data`, selects hardware ops by revision, initializes ACP hardware, and installs a threaded IRQ. It then detects PDM/SDW presence from ACP pin config, ACPI `_WOV`, DMIC ACPI properties, and SoundWire ACPI scanning. Matching child devices are created, SoundWire machines are selected when needed, and runtime PM is enabled. IRQ handling clears status bits, schedules SDW manager work, calls `snd_pcm_period_elapsed()` for PDM, and wakes a threaded handler for SDW DMA period processing.

## Dependencies

The file depends on PCI, ACPI, platform devices, runtime PM, SoundWire AMD initialization, ALSA SoC ACPI machine matching, and `acp63.h` for ACP register offsets, revisions, flags, and device data.

## Integration Points

It is the parent for the PS PDM and SDW DMA platform drivers and for the PDM-only or SoundWire-selected machine driver. It imports SoundWire namespaces and passes ACP base address, revision, link mask, subsystem IDs, and a shared `acp_lock` into lower layers.

## Risks

Revision-specific interrupt mapping is fragile because ACP6.3 and ACP7.x use different SDW1 threshold layouts. Child-device unwind must match the creation path. PDM/SDW discovery relies on firmware data, so incorrect `_WOV`, ACPI child nodes, or pin config can suppress devices. The IRQ path assumes child `pdev` pointers are valid when corresponding status bits are enabled.

## Test/Build Signals

Build signals include `module_pci_driver(ps_acp63_driver)`, SoundWire namespace imports, and successful references to the PS PDM/SDW platform names. Runtime signals are PCI probe logs, child platform devices appearing, SoundWire machine selection debug messages, period interrupts reaching PCM streams, and runtime PM suspend/resume without ACP reset or wake failures.
