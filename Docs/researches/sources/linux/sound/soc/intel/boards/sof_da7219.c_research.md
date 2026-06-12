# Research: sources/linux/sound/soc/intel/boards/sof_da7219.c

## Purpose
This file implements the SOF machine driver for Dialog DA7219 headset codec boards with optional Maxim speaker amplifiers. It handles platform clock/PLL behavior, headset jack reporting, topology-compatible link order, and legacy card names.

## Important APIs and Data Structures
Driver-specific quirk bits mark GLK/CML/JSL boards and MCLK enablement. `struct sof_card_private` carries DA7219 private flags such as `mclk_en` and `pll_bypass`. `platform_clock_control()` controls DA7219 PLL SRM mode through a DAPM supply. `da7219_codec_init()` sets codec sysclk/PLL mode and creates headset/lineout jack pins.

## Control Flow
Probe decodes board quirks, creates a common SOF board context, sets iDisp codec state, applies platform-specific link order/card name changes, enables DA7219 MCLK mode if requested, generates DAI links, fills the DA7219 codec link and optional Maxim amp link, configures codec_conf for smart amps, fixes platform names, and registers the card. Late probe optionally disables MAX98373 speaker pins then builds HDMI controls.

## Dependencies
The file depends on DA7219 codec APIs, SOF board helpers, Maxim helpers, ASoC jack/DAPM, and ACPI machine data. It imports the board-helper and Maxim helper namespaces.

## Integration Points
Board IDs such as `glk_da7219_def`, `cml_da7219_def`, `jsl_da7219_def`, and newer ADL/RPL/MTL variants encode SSP and BT settings. The DA7219 link is generated generically first, then completed with `i2c-DLGS7219:00` and `da7219-hifi`.

## Risks
MCLK/PLL bypass mode depends on topology MCLK being exactly 12.288 or 24.576 MHz. Card-name rewrites preserve userspace compatibility but mutate a static card. Link order and BE IDs must match platform topologies. Unsupported amp types abort probe.

## Test and Build Signals
Build requires DA7219, SOF board helpers, and Maxim helpers. Runtime signals include successful jack creation, platform clock DAPM events, DA7219 PLL mode logs, correct legacy card names on GLK/CML/JSL, and HDMI controls when iDisp is enabled.
