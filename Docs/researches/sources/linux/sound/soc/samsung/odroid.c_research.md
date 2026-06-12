# Research: sources/linux/sound/soc/samsung/odroid.c

## Purpose
This machine driver supports Odroid XU3/XU4 audio with Samsung I2S, primary/secondary front-end links, a backend I2S mixer link, and one or more codecs. It handles clock rate programming and FE/BE sample-rate consistency.

## Important APIs/data structures
`struct odroid_priv` embeds the card and stores `clk_i2s_bus`, `sclk_i2s`, lock-protected backend sample rate, and backend activity state. DAI links are primary FE, `I2S Mixer` BE, and secondary FE. `odroid_card_fe_ops` constrains channels and validates rates; `odroid_card_be_ops` programs clocks and tracks backend activity.

## Control flow
Probe allocates private state, parses card name/widgets/routing, initializes three links, parses CPU and codec child nodes, reduces to two links for old DTs with one CPU DAI, fills CPU DAI names, parses codec DAIs, enables capture only when multiple codecs are present, obtains I2S clocks, and registers the card. BE `hw_params` selects PLL and RFS values by sample rate, sets bus and serial clocks, optionally sets a second codec sysclk, and records the backend rate. FE `hw_params` rejects a new rate while the BE is active at a different rate.

## Dependencies
Dependencies include ASoC, OF helpers, clock APIs, Samsung I2S clock provider names, DAPM route parsing, and codec phandles.

## Integration points
Compatible strings cover Hardkernel and Samsung Odroid XU3/XU4 audio. The driver relies on Samsung I2S DAPM endpoints such as `Mixer DAI TX` for old routing compatibility.

## Risks
`of_count_phandle_with_args` is called on `cpu` without an explicit NULL check after `of_get_child_by_name`. Static DAI link templates are assigned to each card instance. Clock formulas include deliberate `+1`/`+2` offsets for EPLL rounding; removing them could break rates.

## Test/build signals
Build requires `CONFIG_SND_SOC_ODROID`, Samsung I2S, and MAX98090 support. Runtime signals include card registration for one- and two-CPU-DAI DTs, successful clock rate changes for supported sample rates, and FE rejection of mismatched rates while BE is active.
