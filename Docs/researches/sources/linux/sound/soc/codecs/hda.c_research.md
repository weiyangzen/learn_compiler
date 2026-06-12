# Research: sources/linux/sound/soc/codecs/hda.c

## Purpose
Implements an ASoC component wrapper that lets standard HDA codec drivers operate in an ASoC card. It attaches HDA codec devices to an extended HDA bus, invokes legacy codec probes, creates ASoC DAIs from parsed HDA PCMs, and manages runtime/display/link power.

## Important APIs/Data Structures
`hda_codec_create_dais()` allocates `struct snd_soc_dai_driver` entries from the codec's `pcm_list_head`. `hda_codec_register_dais()` registers each DAI, creates DAPM widgets, and attaches HDA PCM stream pointers as DMA data. `hda_codec_probe_complete()` builds controls, registers the codec, and balances bus runtime PM. `soc_hda_ext_bus_ops` exports `hda_hdev_attach()` and `hda_hdev_detach()` for HDA bus integration.

## Control Flow
When an HDA device attaches, `hda_hdev_attach()` optionally skips display codecs without i915 audio component support, allocates a component driver, and registers it with a temporary binder DAI. Component probe obtains the HDA link, powers display codecs when needed, creates the HDA codec device, sets name/regmap, runs the legacy codec probe, parses PCMs, dynamically registers matching ASoC DAIs, and completes registration immediately for non-display codecs. Remove forbids runtime suspend, unregisters DAIs, runs legacy remove, cleans up, powers down display, drops link references, and repairs bus PM balance for incomplete probes.

## Dependencies
Depends on ALSA SoC, HDA codec core, HD-audio extended bus/link APIs, HDA i915 display power, runtime PM, and DAI ops from `hda-dai.c`.

## Integration Points
Exported `soc_hda_ext_bus_ops` is consumed by HDA/ASoC bus glue. Display codec detection uses Intel vendor ID. Dynamic DAI names and stream capabilities are inherited from legacy HDA PCM descriptors, while non-display widgets expose analog/digital/alt analog AIF and pin routes.

## Risks
The attach/probe path has delicate PM/link/display-power balancing, especially for display codecs whose `hda_codec_probe_complete()` may happen later in HDMI machine code. DAI registration depends on non-empty, correctly parsed HDA PCM lists. Runtime assertions expect a specific suspended usage-count state at probe/remove.

## Test/Build Signals
Build validates exported bus ops and use of `snd_soc_hda_codec_dai_ops`. Runtime signals include successful legacy codec probe, PCM parsing, DAI/widget creation, HDA controls for non-display codecs, and no PM reference leaks across probe failure/remove.
