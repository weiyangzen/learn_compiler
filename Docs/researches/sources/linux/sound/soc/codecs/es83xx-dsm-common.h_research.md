# Research: sources/linux/sound/soc/codecs/es83xx-dsm-common.h

## Purpose
Documents and defines the ACPI `_DSM` argument numbers and value encodings used by Everest ES83xx codec platform firmware, plus prototypes for the shared DSM helper functions.

## Important APIs/Data Structures
The header defines platform argument IDs for main/headphone mic type, speaker type, headphone-detect inversion, PCM type, codec type, bus slot, codec-specific gain/volume/ALC fields, DAC/headphone/speaker controls, GPIO functions, and platform clock frequencies. It also defines returned-value constants for DMIC/AMIC selection, speaker topology, HP detect polarity, depop, codec models, line-in gain, ADC GUI step, D2SEPGA gain, ALC enable/target/max/min/timing/noise-gate values, headphone mix/output volume, DAC automute, mono/stereo, GPIO level, and platform clock encoding. Public prototypes are `es83xx_dsm()` and `es83xx_dsm_dump()`.

## Control Flow
This header has no executable control flow. The constants shape the control flow of consumers that query ACPI DSM values and branch on platform wiring or gain choices.

## Dependencies
Requires Linux device types for the function prototypes, typically satisfied by users that include kernel headers before this file. It pairs with `es83xx-dsm-common.c`.

## Integration Points
The definitions are meant for ES83xx codec and machine drivers that need board-specific ACPI data not otherwise expressed by topology or NHLT. The comments note that some Windows-oriented fields are not used by Linux because Linux gets equivalent information from topology or DAI configuration.

## Risks
The file is a large table of firmware ABI constants, so duplicate or ambiguous definitions can be hazardous; `MAIN_CODEC_ADC_GUI_STEP_ARG` and `MAIN_CODEC_ADC_GUI_GAIN_RANGE_ARG` share `0x2c`. Some timing comments appear inconsistent with macro names, so consumers should treat numeric values as ABI encodings rather than parse names. Linux consumers must avoid overusing Windows-only fields when topology already supplies the data.

## Test/Build Signals
Build confirms prototypes and constants compile with DSM helper users. Runtime validation comes from successful `_DSM` reads and sensible decoded board policy, such as matching mic type, speaker topology, and jack polarity to actual hardware.
