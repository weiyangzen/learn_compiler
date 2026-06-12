# Research: sources/linux/sound/soc/intel/atom/sst-mfld-platform-compress.c

## Purpose
This file implements ALSA compressed offload operations for the Atom SST platform. It maps compress open, parameter setup, trigger, pointer, ack, caps, codec caps, metadata, and close requests to the lower `compress_sst_ops` provided by the registered SST DSP device.

## Important APIs/Data Structures
- `sst_platform_compress_ops` is the exported `snd_compress_ops` table used by the ASoC component driver.
- `sst_platform_compr_open()` allocates `sst_runtime_stream`, obtains `sst->compr_ops`, powers the DSP, and stores private runtime data.
- `sst_platform_compr_set_params()` converts MP3/AAC ALSA codec params into `snd_sst_params`, configures ring buffer/fragment metadata, and registers fragment/drain callbacks.
- `sst_platform_compr_trigger()` maps ALSA/compress triggers to start, stop, drain, partial drain, pause, and resume operations.
- `sst_platform_compr_pointer()` and `sst_platform_compr_ack()` handle timestamp and byte-copy accounting.

## Control Flow
Open allocates runtime state and powers the LPE. Set-params resolves the platform stream mapping via `sst_fill_stream_params()`, fills codec-specific fields, points the firmware ring buffer at the compress runtime buffer, and calls the DSP open callback. Trigger operations call the corresponding firmware stream operation if present. Firmware period/drain events invoke callbacks registered in `sst_compress_cb`, which notify ALSA compress core. Free powers down and closes the stream if an ID was allocated.

## Dependencies
The file depends on ALSA compress core, ASoC component APIs, `sst-mfld-platform.h`, global `sst`, and lower-layer callbacks implemented in `sst_drv_interface.c` and `sst_stream.c`. It uses `virt_to_phys()` for the compress runtime buffer and AAC bitstream constants from `sst-mfld-dsp.h`.

## Integration Points
`sst_platform_compress_ops` is attached to `sst_soc_platform_drv` in `sst-mfld-platform-pcm.c`. Its stream parameter mapping uses `struct sst_data` stored as component driver data. Lower DSP operations are registered through `sst_register_dsp()` from the SST core.

## Risks
The file assumes `sst` is available in open without taking the same mutex used by PCM open. It powers on the DSP but ignores the return from `compr_ops->power(true)`. Buffer physical addressing with `virt_to_phys()` depends on how ALSA compress memory was allocated. Codec support is narrow: only MP3 and AAC ADTS/raw are accepted. Pointer math mutates a local copy of `copied_total` with `do_div`, but relies on the DSP timestamp op filling the structure successfully.

## Test/Build Signals
Build requires ALSA compress support and the Atom SST platform. Runtime signals include successful compress device creation, MP3/AAC `set_params`, fragment elapsed notifications, drain notifications, valid `tstamp` values, and caps reporting MP3/AAC support without `codec not supported` errors.
