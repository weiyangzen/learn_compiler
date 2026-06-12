# Research: sources/linux/sound/soc/codecs/hdac_hda.c

## Purpose
Provides ASoC extensions for reusing legacy HDA codec drivers with ASoC platform drivers. It registers fixed analog/digital/alt-analog or HDMI DAIs, maps those DAIs to legacy HDA PCMs, and bridges PCM callbacks into HDA codec operations.

## Important APIs/Data Structures
`struct hdac_hda_priv` from `hdac_hda.h` stores the HDA codec, per-DAI stream tags/formats, display-power need, and device index. Static DAI arrays describe analog/digital/alt analog DAIs and four HDMI playback DAIs. `hdac_hda_dai_ops` provides startup, shutdown, prepare, hw_params, hw_free, and set_stream. `snd_soc_hdac_hda_get_ops()` exports `hdac_ops` for HDA extended bus attach/detach.

## Control Flow
DAI `set_stream` stores stream tags from the HDA stream object. `hw_params` computes the HDA format value and saves it per DAI/direction. `prepare` finds the matching HDA PCM by DAI ID/name, then calls `snd_hda_codec_prepare()`. Startup/close call legacy HDA stream `open`/`close` and manage PCM references; hw_free calls HDA cleanup. Component probe gets the HD-audio link, optionally powers display, creates the HDA codec device, applies optional patch firmware, marks the device as ASoC, sets card/name/regmap, runs the legacy codec probe, parses PCMs, builds controls for non-HDMI codecs, enables runtime PM, and suspends. Device probe registers the proper ASoC component/DAI set based on `need_display_power`.

## Dependencies
Depends on ALSA SoC, HDA codec core, HD-audio extended bus/link APIs, HDA i915 display power, runtime PM, optional HDA patch loader firmware, and declarations from `hdac_hda.h`.

## Integration Points
Exported bus ops are returned by `snd_soc_hdac_hda_get_ops()`. Machine/platform drivers set up `hdac_hda_priv` and attach codecs through HD-audio bus glue. DAPM widgets/routes expose analog/digital/alt analog pins for non-HDMI codecs.

## Risks
DAI-to-PCM matching uses name substring heuristics such as `Analog`, `Digital`, and `HDMI 0`; unusual legacy PCM names may not map. Startup increments PCM references before open but does not undo the get on open failure. PM/link/display-power ordering is sensitive to probe failures and runtime transitions.

## Test/Build Signals
Build should validate fixed DAI arrays, optional patch-loader code, and exported ops. Runtime signals include successful legacy probe, PCM parsing, control creation for non-HDMI, valid stream tags/formats in prepare, and balanced runtime PM/link references.
