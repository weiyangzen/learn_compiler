# Research: sources/linux/include/sound/intel-dsp-config.h

## Purpose
This header declares Intel DSP driver-selection helpers. It lets PCI or ACPI audio drivers ask policy code whether a platform should bind legacy HDA, SST, SOF, or AVS DSP support.

## Important APIs/Data Structures
The enum values are `SND_INTEL_DSP_DRIVER_ANY`, `LEGACY`, `SST`, `SOF`, `AVS`, and `LAST`. APIs are `snd_intel_dsp_driver_probe(struct pci_dev *pci)` and `snd_intel_acpi_dsp_driver_probe(struct device *dev, const u8 acpi_hid[ACPI_ID_LEN])`.

## Control Flow
During probe, an Intel audio driver calls the relevant helper with PCI or ACPI identity data. The helper returns the selected driver class. If `CONFIG_SND_INTEL_DSP_CONFIG` is disabled, inline stubs return `SND_INTEL_DSP_DRIVER_ANY`, leaving selection unconstrained.

## Dependencies
The header forward-declares `struct pci_dev` and uses `struct device`, `u8`, and `ACPI_ID_LEN` from includer context. Runtime implementation depends on `CONFIG_SND_INTEL_DSP_CONFIG`.

## Integration Points
Intel HDA, SST, SOF, and AVS probe paths use this header to avoid multiple drivers binding the same hardware incorrectly. It is a policy boundary rather than a hardware programming interface.

## Risks
Incorrect selection can load the wrong driver stack and break audio or firmware loading. The disabled-config fallback can mask missing policy coverage. ACPI HID and PCI ID matching must stay current with platform tables in implementation files.

## Test/Build Signals
Build signals are Intel audio drivers compiling with and without the config helper. Runtime signals include expected driver selection on known Intel platforms and no competing probes for the same audio controller.
