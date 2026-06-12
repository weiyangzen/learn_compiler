# Research: sources/linux/sound/soc/generic/simple-card.c

## Purpose
This file implements the generic `simple-audio-card` and `simple-scu-audio-card` ASoC machine drivers. It converts simple DT descriptions into ASoC DAI links for normal CPU-codec links and selectable DPCM topologies.

## Important APIs/Data Structures
Key local functions are `simple_probe()`, `simple_get_dais_count()`, `simple_parse_of()`, `simple_for_each_link()`, `simple_dai_link_of()`, and `simple_dai_link_of_dpcm()`. It uses `PREFIX` for `simple-audio-card,` properties, `DAI` for `sound-dai`, and `DPCM_SELECTABLE` as match data for SCU cards.

## Control Flow
Probe allocates `simple_util_priv`, sets up the card, counts links, allocates shared arrays through `simple_util_init_priv()`, then parses OF or legacy platform data. OF parsing walks top-level or child `simple-audio-card,dai-link` nodes twice: CPU links first, codec/dummy links second. Normal links parse CPU, codec, optional platform, DAI format, direction, trigger order, and MCLK. DPCM links create FE CPU-dummy and BE dummy-codec links with conversion fixups.

## Dependencies
The driver depends on simple-card utility helpers, OF phandle parsing, optional child platform population for additional devices, ASoC card registration, and the common ASoC PM ops.

## Integration Points
DT integration includes compatible strings `simple-audio-card` and `simple-scu-audio-card`, `sound-dai` phandles, `codec`, `plat`, `additional-devs`, `aux-devs`, `widgets`, `routing`, `pin-switches`, `mclk-fs`, and conversion properties.

## Risks
DPCM selection is heuristic: multiple child nodes or convert properties switch parsing mode for SCU cards. Link counting and parsing must stay in sync or allocated arrays will be misindexed. Legacy platform data has stricter required fields and fewer safety checks than OF parsing.

## Test/Build Signals
Build signals include compiling with `CONFIG_SND_SOC_SIMPLE_CARD`. Runtime tests should check single-link, multi-link, DPCM conversion, additional device population, jack setup, and parse failures through `dev_err_probe()`.
