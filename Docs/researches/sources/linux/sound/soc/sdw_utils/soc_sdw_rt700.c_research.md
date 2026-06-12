# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_rt700.c

## Purpose
This file supplies Realtek RT700 SoundWire headset/speaker runtime initialization for the generic ASoC machine helpers.

## Important APIs/Data Structures
- `rt700_map[]` routes `rt700 HP` to `Headphones`, `rt700 SPK` to `Speaker`, and `AMIC` to `rt700 MIC2`.
- `rt700_jack_pins[]` maps `Headphones` and `AMIC` to headphone and microphone jack masks.
- `asoc_sdw_rt700_rtd_init()` is the exported RT700 runtime init.

## Control Flow
The callback appends `hs:rt700` to the card components string, adds three DAPM routes, creates a `Headset Jack` with headset and four button capabilities, maps button bits to input key codes, and registers the jack with the RT700 component.

## Dependencies
The file uses ASoC card/DAPM/control/jack APIs, input key definitions, and SoundWire utility declarations. `soc_sdw_utils.c` selects this callback for RT700 codec info.

## Integration Points
Routes connect codec pins to generic card widgets/controls defined in `soc_sdw_utils.c`. Jack creation goes through `soc-card.c`; codec jack registration goes through `soc-component.c`.

## Risks
RT700 uses plural `Headphones` and `AMIC`, unlike several other helpers. User-space/profile assumptions and DAPM route names must preserve those exact strings. The helper has no special cleanup path if jack registration fails after jack creation.

## Test/Build Signals
Build signal is successful `SND_SOC_SDW_UTILS` export resolution. Runtime validation includes created jack device, correct button events, functional headphone/mic routes, and no `rt700 map addition failed` or jack callback errors.
