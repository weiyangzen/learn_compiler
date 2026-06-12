# Research: sources/linux/sound/soc/intel/boards/sof_ti_common.h

## Purpose
This header exposes TAS2563 constants and the helper prototype for Intel SOF boards using Texas Instruments speaker amps.

## Important APIs and Data Structures
It defines `TAS2563_CODEC_DAI`, `TAS2563_DEV0_NAME`, and `sof_tas2563_dai_link()`.

## Control Flow
No runtime control flow is present in the header.

## Dependencies
It depends on ASoC and Intel SSP ACPI codec identifiers.

## Integration Points
Board drivers include it to complete an amp DAI link when `CODEC_TAS2563` is detected.

## Risks
The device macro targets only I2C instance `:00`; different ACPI layouts require implementation changes.

## Test and Build Signals
Build should resolve TAS2563 ACPI HID macros and helper prototypes. Runtime behavior is covered by the `.c` helper.
