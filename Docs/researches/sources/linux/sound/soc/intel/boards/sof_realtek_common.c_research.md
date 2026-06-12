# Research: sources/linux/sound/soc/intel/boards/sof_realtek_common.c

## Purpose
This file provides shared Realtek amplifier helpers for Intel SOF machine drivers. It supports RT1011, RT1015P, RT1015, RT1308, and RT1019P speaker configurations.

## Important APIs and Data Structures
Exports include DAI-link and codec-conf helpers for RT1011, RT1015P, RT1015, RT1308, and RT1019P. Static DAPM controls/widgets/routes describe two-speaker, four-speaker, and single-speaker outputs. Codec-conf arrays apply left/right and woofer/tweeter name prefixes. Runtime ops configure PLL, sysclk, TDM slots, and RT1308 MCLK-derived clocks.

## Control Flow
Each helper fills a caller-provided amp DAI link with codec components, init callbacks, and ops. Init callbacks add DAPM controls/routes based on ACPI codec count. `get_num_codecs()` scans ACPI for codec HID instances. Hardware-params callbacks program codec clocks and TDM masks from topology parameters.

## Dependencies
Dependencies include ASoC, ACPI enumeration, SOF DAI clock helpers, Realtek codec headers, Intel SoC quirk helpers, and UAPI PCM definitions.

## Integration Points
SOF board drivers call these helpers after common link generation when ACPI detection selects a Realtek amplifier. Codec_conf prefixes ensure routes like `Left SPO`, `WR SPO`, or `SPOL` bind to the correct codec instance.

## Risks
Invalid ACPI codec counts are runtime failures or logged errors. TDM mask arrays assume codec iteration order matches physical channel placement. Some compatibility paths depend on `soc_intel_is_cml()` and preserve old control names. RT1308 requires a valid topology MCLK.

## Test and Build Signals
Build requires Realtek codec headers and the exported namespace. Runtime validation includes expected speaker controls, correct codec_conf prefixes, successful PLL/sysclk/TDM calls, and no invalid codec-count or codec-index logs.
