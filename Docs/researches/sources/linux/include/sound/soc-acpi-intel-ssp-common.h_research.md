# Research: sources/linux/include/sound/soc-acpi-intel-ssp-common.h

## Purpose
This header centralizes Intel SSP/I2S ACPI codec and amplifier identifiers plus helper APIs for detecting codec type and deriving names or topology suffixes.

## Important APIs and Data Structures
It defines ACPI HID strings for Cirrus Logic, Dialog, Everest, Maxim, Nuvoton, Realtek, and Texas Instruments codecs/amplifiers. `enum snd_soc_acpi_intel_codec` enumerates headphone codecs and speaker amplifiers, with `CODEC_NONE` for no match. APIs include `snd_soc_acpi_intel_detect_codec_type()`, `snd_soc_acpi_intel_detect_amp_type()`, `snd_soc_acpi_intel_get_codec_name()`, `snd_soc_acpi_intel_get_codec_tplg_suffix()`, and `snd_soc_acpi_intel_get_amp_tplg_suffix()`.

## Control Flow
Intel machine-selection or topology-name code asks the detector helpers to inspect ACPI devices under a given `struct device`. The returned enum can then be converted to a codec name or suffix for topology file construction.

## Dependencies
The header depends on Linux device objects through function prototypes and on ACPI HID string conventions. It is used with `soc-acpi.h` machine descriptors and Intel SSP machine drivers.

## Integration Points
It supports dynamic topology selection for Intel SSP boards where BIOS reports one of several possible headphone codecs or speaker amplifiers. The suffix helpers feed `snd_soc_acpi_mach` topology naming policy.

## Risks
HID strings must match firmware exactly; a typo or missing codec enum prevents detection. Codec and amplifier suffixes must remain aligned with available topology filenames. Detector helpers must distinguish headphone codec versus amplifier categories correctly.

## Test and Build Signals
Build signals include Intel SSP machine code compiling against the enum and helper prototypes. Runtime signals include detected codec/amp type matching ACPI firmware, generated topology suffixes matching installed topology files, and `CODEC_NONE` only when no supported device is present.
