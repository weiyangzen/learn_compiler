# Research: sources/linux/sound/soc/uniphier/aio-compress.c

## Purpose
This file implements compressed audio operations for UniPhier AIO, focused on IEC61937 over S/PDIF. It allocates a DMA-mapped ring buffer, validates compressed codec parameters, programs AIO DMA/port/interface blocks, converts IEC61937 payload layout for output, and reports compressed stream position.

## Important APIs/Data Structures
The exported `uniphier_aio_compress_ops` provides open, free, get/set params, trigger, pointer, copy, get_caps, and get_codec_caps. It operates on `struct uniphier_aio_sub` fields such as `cstream`, `compr_area`, `compr_addr`, `compr_bytes`, ring offsets/totals, IEC header/type state, pass-through flag, and runtime compressed params. Supported codec caps are IEC61937 with S/PDIF profile and AC3/MPEG/MP3/DTS modes.

## Control Flow
Open rejects concurrent compressed use, marks pass-through, allocates and maps an audio ring buffer, then initializes AIO routing. `set_params` accepts only `SND_AUDIOCODEC_IEC61937` plus S/PDIF profile, stores params, resets port/SRC, and calls prepare. Prepare configures DMA channel, ring buffer, pass-through port params, stream type, port enable, and interface params. Trigger starts or stops the DMA channel under the substream spinlock. Copy moves data between user space and the ring, converting 32-bit IEC input words into doubled AIO output format and detecting Pc stream type changes.

## Dependencies
The file depends on ALSA compressed audio APIs, ASoC component APIs, DMA mapping, user-copy helpers, ring helpers and hardware programming functions from `aio.h`/`aio-core.c`, and constants such as `AUD_RING_SIZE` and IEC61937 markers.

## Integration Points
`aio-cpu.c` attaches compressed support through DAI ops that use `snd_soc_new_compress`. The AIO core functions program ring buffer, DMA channel, port, interface, and S/PDIF stream type hardware. The compressed runtime is accessed through `rtd->compr`.

## Risks
Only IEC61937 S/PDIF is accepted. The output copy path doubles data size and relies on available ring space divided by two, so offset/threshold errors can corrupt streaming. `uniphier_aio_compr_open()` does not clear `sub->cstream` if DMA allocation or `aio_init()` fails. DMA direction depends on the selected hardware port direction.

## Test/Build Signals
Build requires `SND_SOC_COMPRESS` selected by Kconfig and AIO helper symbols. Runtime signals include `-EBUSY` on duplicate open, error logs for unsupported codec/profile, valid caps reporting for IEC61937, and changing stream type when Pc headers appear in copied data.
