# Research: sources/linux/sound/hda/core/intel-dsp-config.c

## Purpose
`intel-dsp-config.c` selects which Intel audio driver family should bind to a platform: legacy HDA, SST/AVS, SOF, or a forced module-parameter choice. It centralizes PCI and ACPI platform quirks, DMI matches, codec HID checks, DMIC detection, and SoundWire detection.

## Important APIs/Data Structures
The exported entry points are `snd_intel_dsp_driver_probe()` for PCI HDA devices and `snd_intel_acpi_dsp_driver_probe()` for ACPI DSP devices. `struct config_entry` stores flags, PCI device IDs, ACPI HIDs, DMI tables, and optional codec HID lists. Important flags include `FLAG_SOF`, `FLAG_SST`, `FLAG_SOF_ONLY_IF_DMIC`, `FLAG_SOF_ONLY_IF_SOUNDWIRE`, and `FLAG_SST_ONLY_IF_DMIC`.

## Control Flow
PCI probing rejects non-Intel devices, treats older HSW/BDW/BYT/BSW display-audio devices as legacy/any, then honors a valid `dsp_driver` override. It inspects PCI class information to distinguish legacy HDA from DSP-capable modes, finds the first matching config entry, and evaluates conditional requirements for SoundWire or DMIC presence. ACPI probing matches HIDs in a smaller table and maps flags to SST or SOF.

## Dependencies
The file depends on PCI IDs, DMI, ACPI device presence, NHLT helpers, SoundWire ACPI scan helpers, and Kconfig-controlled table fragments for SOF/SST/AVS platform support.

## Integration Points
HDA PCI and ACPI platform drivers use the exported probes before binding. `intel_nhlt_*` calls validate SSP endpoints for codec HID quirks and detect DMICs. SoundWire integration is imported through the `SND_INTEL_SOUNDWIRE_ACPI` namespace.

## Risks
The config tables are order-dependent; the first successful match wins. Missing or malformed NHLT data can suppress codec-HID matches. Firmware that omits DMIC/SoundWire descriptions can push selection toward legacy. A forced module parameter can override automatic selection except where explicitly unsupported.

## Test/Build Signals
Build signals are Kconfig combinations for SOF, SST, AVS, SoundWire, and HDA legacy. Runtime signals include `dev_dbg()`, `dev_info_once()` messages for DMIC/SoundWire choices, and correct binding to `snd_hda_intel`, SOF, SST, or AVS on known Intel platforms.
