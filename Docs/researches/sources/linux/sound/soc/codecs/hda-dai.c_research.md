# Research: sources/linux/sound/soc/codecs/hda-dai.c

## Purpose
Provides generic ASoC DAI operations that bridge ALSA SoC PCM lifecycle callbacks to legacy HDA codec PCM stream operations.

## Important APIs/Data Structures
The exported object is `snd_soc_hda_codec_dai_ops`, with `.startup`, `.shutdown`, `.hw_free`, and `.prepare`. The callbacks operate on `struct hda_codec`, `struct hda_pcm`, `struct hda_pcm_stream`, `struct hdac_stream`, and `struct snd_pcm_substream`. The stream metadata is retrieved from DAI DMA data set elsewhere during dynamic DAI registration.

## Control Flow
On startup, the code maps the DAI device to an HDA codec, retrieves the stream info from ASoC DMA data, finds the enclosing HDA PCM, increments PCM use count, and calls the HDA stream `open` op. Shutdown calls the HDA stream `close` op and decrements the use count. `hw_free` delegates cleanup to `snd_hda_codec_cleanup()`. `prepare` calculates HDA stream format bits from runtime format/subformat/maxbps, builds the HDA format value, and calls `snd_hda_codec_prepare()` with the assigned stream tag.

## Dependencies
Depends on ALSA SoC DAI APIs, HDA codec core helpers, HD-audio stream format helpers, and declarations from `hda.h`.

## Integration Points
Used by `hda.c` when it dynamically creates ASoC DAI drivers from parsed HDA PCM descriptors. The DAI setup must call `snd_soc_dai_init_dma_data()` with the HDA PCM stream pointers so these callbacks can locate the correct HDA stream.

## Risks
The code assumes valid DMA data and stream ops are present; missing setup would produce invalid container lookups or NULL ops. Runtime private data must be an `hdac_stream` so `prepare` can read `stream_tag`. Error handling on shutdown logs close failures but cannot recover.

## Test/Build Signals
Build validates exported symbol linkage to `hda.c`. Runtime signals include successful HDA stream open/close around ASoC PCM use, valid HDA format generation during prepare, and cleanup on hw_free without leaked PCM references.
