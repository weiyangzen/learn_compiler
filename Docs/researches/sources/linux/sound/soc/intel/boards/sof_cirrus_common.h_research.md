# Research: sources/linux/sound/soc/intel/boards/sof_cirrus_common.h

## Purpose
This header exposes shared Cirrus Logic amplifier constants and helper prototypes for Intel SOF machine drivers.

## Important APIs and Data Structures
It defines `CS35L41_CODEC_DAI`, four static ACPI-derived device-name macros, and the APIs `cs35l41_set_dai_link()` and `cs35l41_set_codec_conf()`.

## Control Flow
There is no runtime control flow. Board drivers use the macros and prototypes during DAI-link and codec-conf setup.

## Dependencies
It depends on ASoC and ACPI Intel SSP codec identifiers from `sound/soc-acpi-intel-ssp-common.h`.

## Integration Points
It is included by `sof_ssp_amp.c` and any SOF board driver that selects CS35L41 amps through ACPI detection.

## Risks
Device-name macros encode I2C instance names, while the implementation dynamically discovers physical node names; callers should rely on the helper rather than hard-coding these names for complex boards.

## Test and Build Signals
Build should resolve the CS35L41 helper prototypes and ACPI HID macros. Runtime validation is covered by the `.c` helper report.
