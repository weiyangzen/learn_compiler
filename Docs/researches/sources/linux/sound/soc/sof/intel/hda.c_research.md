# Research: sources/linux/sound/soc/sof/intel/hda.c

## Purpose
This is the generic Intel SOF HDaudio platform driver implementation. It initializes the HDA bus and DSP MMIO, probes streams/codecs/SoundWire, handles interrupts, selects ASoC machine drivers and topology names, manages probe/remove paths, and registers SOF client devices.

## Important APIs and Data Structures
- SoundWire callbacks `sdw_callback` and `sdw_ace2x_callback` bridge SoundWire stream setup to either topology DAI config or ACE2+ HDA DAI callbacks.
- `hda_dsp_probe_early()`, `hda_dsp_probe()`, `hda_dsp_remove()`, and `hda_dsp_remove_late()` form the main lifecycle.
- `hda_dsp_interrupt_handler()` and `hda_dsp_interrupt_thread()` dispatch stream, IPC, SoundWire, wake, mic privacy, and codec events.
- `hda_machine_select()` chooses I2S/DMIC, SoundWire, or generic HDA machines and mutates topology filenames using NHLT, codec, amplifier, BT, and SSP quirks.
- `hda_pci_intel_probe()` gates PCI binding through `snd_intel_dsp_driver_probe()`.
- Module parameters include SoundWire clock-stop quirks, MSI selection, HDA model, DMIC count override, MCLK override, and BT link mask override.

## Control Flow
Early probe validates PCI class when DSP mode is required, looks up chip information, allocates `struct sof_intel_hda_dev`, and maps the HDA BAR through `hda_init()`. Main probe creates the DMIC codec device, maps DSP BAR when not DSP-less, configures DMA masks, initializes streams, allocates IRQ/MSI, clears PCI TCSEL, initializes controller capabilities, scans/probes SoundWire, probes HDA codecs, configures PP capability and mailbox offsets, optionally starts SoundWire early on ACE2+, initializes NHLT, and returns.

Interrupt handling disables global interrupts in the hard IRQ and uses the thread to process HDA stream status, platform IPC IRQs, SoundWire IRQs and mic privacy, SoundWire wake events, and codec state changes before re-enabling global interrupts. Machine selection first tries ACPI I2S/DMIC machines, then SoundWire when no external HDA codec is present, then generic HDA. It also generates default SoundWire machine descriptions for ACE2+ SDCA peripherals when no table matches.

## Dependencies
The file depends on Linux PCI/ACPI/debugfs/SoundWire APIs, Intel NHLT parsing, ASoC ACPI match tables, SOF PCI/core ops, SOF topology helpers, HDA codec/i915 helpers, HDA multi-link helpers, and platform descriptor callbacks in `struct sof_intel_dsp_desc`.

## Integration Points
All platform PCI files call `hda_pci_intel_probe()` and provide `sof_dev_desc` structures consumed here. Platform files such as `icl.c`, `mtl.c`, `lnl.c`, and `nvl.c` fill chip callbacks used by `hda.c` for IPC, SoundWire IRQs, power-down, and boot. `hda-stream.c` supplies stream lifecycle and IRQ work. `hda-probes.c` supplies SOF client registration. ASoC machine drivers consume `mach_params` populated here.

## Risks
Probe and remove touch many subsystems, so error-unwind ordering is critical. SoundWire flows differ before and after ACE2.0 and require correct EML mutex/hlink availability. Machine selection mutates topology filenames through many quirk combinations, making regressions likely when adding codec/amp/BT/SSP cases. The assigned source includes duplicated calls/lines in several places, including `sdw_intel_exit()` and repeated comments, which should be treated as maintenance/build-review signals. Interrupt dispatch assumes platform `check_*_irq` callbacks correctly filter invalid `0xffffffff` reads.

## Test and Build Signals
Build coverage spans many configs: HDA codec enabled/disabled, SoundWire enabled/disabled, debug enabled/disabled, and nocodec support. Runtime signals include PCI driver selection logs, DSP class validation, stream init, IRQ mode selection, SoundWire ACPI scan/probe/startup logs, codec mask logs, topology filename selection, NHLT DMIC/SSP/BT detection, and clean remove without leaked IRQs or DMA buffers.
