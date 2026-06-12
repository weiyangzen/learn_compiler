# Research: sources/linux/sound/soc/intel/boards/sof_nuvoton_common.h

## Purpose
This header exposes constants and the DAI-link helper prototype for Nuvoton NAU8318 speaker amps on Intel SOF boards.

## Important APIs and Data Structures
It defines `NAU8318_CODEC_DAI`, `NAU8318_DEV0_NAME`, and `nau8318_set_dai_link()`.

## Control Flow
No runtime flow is present. Consumers call the helper during DAI-link completion.

## Dependencies
The header depends on ASoC and Intel SSP ACPI codec identifiers.

## Integration Points
It is included by board drivers that can pair a headset codec with a NAU8318 amp, notably `sof_nau8825.c`.

## Risks
The helper covers only the first I2C instance and the DAI name `nau8315-hifi`; alternate wiring requires updates.

## Test and Build Signals
Build should resolve NAU8318 ACPI HID macros and the helper prototype. Runtime signals come from the implementation report.
