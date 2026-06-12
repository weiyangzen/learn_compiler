# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_maxim.c

## Purpose
This file supports Maxim SoundWire speaker codecs, specifically MAX98363 and MAX98373 style amp links, for the generic SoundWire ASoC machine helper layer.

## Important APIs/Data Structures
- `maxim_part_id` records the selected codec part during init.
- `SOC_SDW_PART_ID_MAX98363` and `SOC_SDW_PART_ID_MAX98373` select variant behavior.
- `max_98373_dapm_routes[]` maps `Left BE_OUT`/`Right BE_OUT` into `Left Spk`/`Right Spk`.
- `max_98373_sdw_ops` overrides SoundWire stream ops to add speaker-pin enable/disable around prepare and hw_free.
- `asoc_sdw_maxim_spk_rtd_init()` and `asoc_sdw_maxim_init()` are exported helpers.

## Control Flow
Runtime init adds two speaker routes. For MAX98373, `asoc_sdw_maxim_init()` installs custom ops and a late-probe callback. The prepare path calls generic `asoc_sdw_prepare()` and then enables per-prefix speaker pins. The hw-free path calls generic `asoc_sdw_hw_free()` and disables those pins. Late probe disables left and right speaker pins after boot.

## Dependencies
Depends on ASoC controls, DAPM, ACPI, and the shared SoundWire stream wrappers in `soc_sdw_utils.c`. It is selected by Maxim entries in `codec_info_list`.

## Integration Points
The init function mutates `info->amp_num`, `dai_links->ops`, and `info->codec_card_late_probe`, which are later consumed by generic SoundWire card setup and `asoc_sdw_card_late_probe()`.

## Risks
`maxim_part_id` is file-global, so concurrent or mixed-card setups rely on serialized machine init assumptions. The speaker-pin helper ignores per-pin errors except for sync success, returning zero even if an individual enable/disable failed. Prefix-derived pin names must match registered DAPM pins.

## Test/Build Signals
Expected build signal is successful linkage to generic SoundWire wrappers. Runtime signals include route addition success, late-probe pin disable success, and no `Invalid maxim_part_id` or route-add errors.
