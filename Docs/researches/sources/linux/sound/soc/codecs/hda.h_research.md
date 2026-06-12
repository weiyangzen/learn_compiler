# Research: sources/linux/sound/soc/codecs/hda.h

## Purpose
Declares shared HDA/ASoC wrapper interfaces used by `hda.c` and `hda-dai.c`.

## Important APIs/Data Structures
`hda_codec_is_display(codec)` is a macro that classifies Intel display codecs by checking the upper 16 bits of `codec->core.vendor_id` for `0x8086`. The header declares exported `snd_soc_hda_codec_dai_ops`, `soc_hda_ext_bus_ops`, and `hda_codec_probe_complete()`.

## Control Flow
No runtime control flow is implemented in this header. The display-codec macro is used in attach/probe/remove decisions to gate i915 display power, DAPM widget creation, and completion timing.

## Dependencies
Requires HDA codec and HD-audio extended bus types to be visible to including C files. It is included after relevant ALSA/HDA headers in the source files.

## Integration Points
`hda-dai.c` defines `snd_soc_hda_codec_dai_ops`; `hda.c` consumes those ops, defines `soc_hda_ext_bus_ops`, and exports `hda_codec_probe_complete()`. Other HDA/ASoC glue code can include this header to access those shared objects.

## Risks
Display codec detection is vendor-ID based, not function-group based, so it assumes Intel display audio codec IDs follow the expected pattern. The header intentionally exposes only a small ABI; consumers still need full HDA/ASoC context to use the declarations safely.

## Test/Build Signals
Successful compilation of `hda.c` and `hda-dai.c` confirms declarations and macro use. Runtime signals include correct branching for Intel display codecs and successful linkage of exported symbols.
