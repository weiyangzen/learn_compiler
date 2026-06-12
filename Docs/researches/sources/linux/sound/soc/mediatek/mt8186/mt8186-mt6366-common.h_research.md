# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-mt6366-common.h

## Purpose
This header declares the shared MT8186 MT6366 machine-driver helper APIs implemented in `mt8186-mt6366-common.c`.

## Important APIs/Data Structures
- `mt8186_mt6366_init(struct snd_soc_pcm_runtime *rtd)` initializes codec/AFe MTKAIF protocol state and DAPM.
- `mt8186_mt6366_card_set_be_link(struct snd_soc_card *card, struct snd_soc_dai_link *link, struct device_node *node, char *link_name)` patches a backend link's codec list from a device-tree node when its name matches.

## Control Flow
The header has no runtime control flow. It enables compile-time sharing of the two helper prototypes between the common implementation and machine-driver implementation.

## Dependencies
The header forward-uses ALSA SoC and device-tree types (`snd_soc_pcm_runtime`, `snd_soc_card`, `snd_soc_dai_link`, and `device_node`) without including their definitions. Users must include suitable ALSA/device-tree headers before or alongside this header.

## Integration Points
`mt8186-mt6366.c` includes this header and calls both declared functions. The implementation file includes the same header to keep prototypes consistent.

## Risks
The `link_name` parameter is mutable `char *` even though callers pass string literals; a `const char *` would better describe usage. Missing prerequisite type declarations in future include contexts could cause compile errors because this header is intentionally minimal.

## Test/Build Signals
Build signals are prototype consistency between caller and implementation and successful compilation of files including the header. There are no direct runtime signals beyond the behavior of the declared functions.
