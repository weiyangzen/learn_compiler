# Research: sources/linux/sound/soc/intel/boards/sof_rt5682.c

## Purpose
This SOF machine driver supports Realtek RT5682, RT5682S, and RT5650 headset codec boards with many optional speaker amplifier combinations, DMIC, HDMI, HDMI capture, and BT offload.

## Important APIs and Data Structures
Driver quirks encode MCLK enablement plus common SSP/HDMI/BT fields. `sof_rt5682_codec_init()` handles MCLK setup, ASRC selection, legacy clock changes, jack creation, and codec jack attachment. `sof_rt5682_hw_params()` selects PLL/sysclk sources for RT5650, RT5682, and RT5682S. The driver completes generic codec and amp links using Maxim, Realtek, and TI helpers.

## Control Flow
Probe applies platform ID quirks, DMI quirks, and optional module override, creates a common SOF board context, adjusts behavior for RT5650, BYT/CHT, GLK, and CML compatibility cases, obtains legacy MCLK when needed, builds links, fills codec and amp link details, sets codec_conf for smart amps, fixes platform names, and registers the card. Late probe disables MAX98373 speaker pins and builds HDMI controls.

## Dependencies
It depends on RT5682/RT5682S/RT5645 codec APIs, ASoC, common clock framework, DMI, SOF board helpers, Maxim/Realtek/TI amp helpers, and Intel SoC quirk helpers.

## Integration Points
The platform ID table covers many SoC generations and topology variants. The common board helper supplies link skeletons; this file supplies concrete codec components such as `i2c-10EC5682:00`, `i2c-RTL5682:00`, and `i2c-10EC5650:00`.

## Risks
Clock configuration is complex and codec-specific; wrong MCLK/BCLK values can select the wrong PLL path or fail sysclk setup. Static card mutation for legacy names is not multi-instance safe. BYT/CHT disables DMIC and HDMI because topology support differs. Unsupported amp or codec types abort probe.

## Test and Build Signals
Build requires the SOF board-helper, Maxim, Realtek, and TI helper namespaces plus Realtek codec headers. Runtime signals include quirk logging/override, valid MCLK or BCLK discovery, headset jack creation, successful PLL/sysclk/TDM calls, correct card naming on legacy platforms, and HDMI controls when iDisp is present.
