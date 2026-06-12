# Research: sources/linux/sound/soc/intel/boards/sof_nuvoton_common.c

## Purpose
This file provides the shared Nuvoton NAU8318 speaker amplifier helper for Intel SOF machine drivers.

## Important APIs and Data Structures
The exported API is `nau8318_set_dai_link()`. Static arrays define one speaker DAPM control, widget, route, and one codec DAI component using `NAU8318_DEV0_NAME` and `NAU8318_CODEC_DAI`.

## Control Flow
The helper assigns the codec component array, codec count, and init callback to a caller-provided DAI link. The init callback adds the speaker DAPM widget, card control, and route, returning the first failure.

## Dependencies
It depends on ASoC, SOF headers, and constants from `sof_nuvoton_common.h`.

## Integration Points
NAU8825-based board drivers call this helper when ACPI detection selects `CODEC_NAU8318` as the speaker amplifier.

## Risks
Only one NAU8318 component is supported. Boards with multiple amps or different DAI names would need extension. The route assumes codec output pin `Speaker`.

## Test and Build Signals
Build requires the exported namespace `SND_SOC_INTEL_SOF_NUVOTON_COMMON`. Runtime signals are successful speaker DAPM control creation and a registered DAI link to `i2c-<NAU8318 HID>:00`.
