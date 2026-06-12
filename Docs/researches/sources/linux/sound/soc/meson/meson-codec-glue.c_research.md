# Research: sources/linux/sound/soc/meson/meson-codec-glue.c

## Purpose
Provides reusable helpers for Meson codec-glue components that bridge input playback DAIs to output capture DAIs in codec-to-codec links while preserving stream parameters and DAI format.

## Important APIs/data structures
Exports input data access, input `hw_params`, input `set_fmt`, input DAI probe/remove, and output startup helpers. `struct meson_codec_glue_input` stores `snd_soc_pcm_stream params` plus DAI format.

## Control flow
Input DAI probe allocates glue state and stores it as playback DMA data. Input `hw_params()` snapshots rate, format, channels, and sig bits; `set_fmt()` snapshots DAI format. Output startup walks DAPM source paths inside the same component to find the connected DAI input, replaces c2c link params, and applies the saved format to the runtime.

## Dependencies
Depends on ASoC DAPM graph traversal, `snd_soc_runtime_set_dai_fmt()`, PCM parameter helpers, and heap allocation/free.

## Integration points
Used by `g12a-toacodec.c` and `g12a-tohdmitx.c` input/output DAI ops. It expects DAPM routes to connect an output widget back to exactly one input DAI in the same component.

## Risks
If DAPM graph traversal cannot find an input, output startup fails. The output path requires `dai_link->c2c_params`; missing codec-to-codec setup produces `-EINVAL`. Stored parameters are only as current as the last input `hw_params()`.

## Test/build signals
Build verifies exported symbols match the header. Runtime signals are successful c2c startup after source mux selection and correct propagation of rate/format/channels.
