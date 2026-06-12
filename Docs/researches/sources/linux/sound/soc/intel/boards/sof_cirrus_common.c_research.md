# Research: sources/linux/sound/soc/intel/boards/sof_cirrus_common.c

## Purpose
This file provides shared Cirrus Logic CS35L41/CS35L53 smart amplifier setup for Intel SOF machine drivers. It discovers up to four ACPI amplifier instances, assigns speaker prefixes, and configures runtime clocks/channel maps.

## Important APIs and Data Structures
Exports are `cs35l41_set_dai_link()` and `cs35l41_set_codec_conf()`. Static arrays provide DAPM controls/widgets/routes for woofer/tweeter left/right speakers. `cs35l41_compute_codec_conf()` populates `cs35l41_components` and `cs35l41_codec_conf` based on ACPI UID to speaker-position mapping.

## Control Flow
The DAI link setup computes codec configuration, assigns codecs, init callback, and ops. Init adds all speaker widgets, controls, and routes. `cs35l41_hw_params()` gets topology BCLK, sets DAI and component sysclk, and applies a fixed channel map based on codec index.

## Dependencies
It depends on ASoC, SOF DAI clock helpers, ACPI device lookup, and the CS35L41 codec definitions. The file assumes HID `CSC3541` and UID strings `0` through `3`.

## Integration Points
Board drivers call the exported helpers when `amp_type` is `CODEC_CS35L41`. Name prefixes in `codec_conf` ensure DAPM routes such as `WL SPK` and `TR SPK` bind to the correct physical amps.

## Risks
The code expects exactly two or four amps; other counts are warned but still propagated. `cs35l41_set_codec_conf()` sets `num_configs` to the full array size, not the discovered count, so stale/empty entries are a potential integration hazard. Channel-map indexing assumes codecs are ordered consistently with discovered positions.

## Test and Build Signals
Build requires CS35L41 codec support and the exported namespace. Runtime signals include detected ACPI physical nodes, speaker controls with WL/WR/TL/TR prefixes, valid BCLK from topology, and successful sysclk/channel-map setup.
