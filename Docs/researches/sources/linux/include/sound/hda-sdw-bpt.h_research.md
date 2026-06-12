# Research: sources/linux/include/sound/hda-sdw-bpt.h

## Purpose
This header declares the HDA SoundWire Bulk Payload Transport interface. It provides open/send/wait/close operations for paired TX/RX HDA extended streams plus a helper for DMA buffer-size alignment.

## Important APIs/Data Structures
Enabled builds export `hda_sdw_bpt_open()`, `hda_sdw_bpt_send_async()`, `hda_sdw_bpt_wait()`, `hda_sdw_bpt_close()`, and `hda_sdw_bpt_get_buf_size_alignment()`. The API uses `struct device`, `struct hdac_ext_stream`, and `struct snd_dma_buffer`, with byte counts and DMA bandwidth arguments for TX and RX BDL buffers. Disabled builds provide inline stubs that warn once and return `-EOPNOTSUPP`, except alignment returns zero.

## Control Flow
The expected sequence is open BPT for a SoundWire link with TX/RX stream pointers and DMA buffers, send asynchronously, wait for completion, then close and release streams/buffers. Alignment can be queried before allocating or sizing buffers.

## Dependencies
The header includes `<linux/device.h>` and forward-declares stream and DMA buffer types. It depends on `CONFIG_SND_SOF_SOF_HDA_SDW_BPT` to select real implementations versus stubs and on errno/warn helpers being visible through kernel includes.

## Integration Points
SOF HDA SoundWire code uses this interface for bulk payload transfers over HDA DMA streams, likely for firmware or sideband transfer workflows that need both transmit and receive buffers.

## Risks
The API requires paired TX/RX stream lifecycle management; leaking or reusing streams after close can corrupt later DMA operations. Disabled stubs loudly warn but return unsupported, so callers need a fallback path. Buffer sizing must honor alignment or hardware DMA may fail.

## Test/Build Signals
Build signal is successful compilation with BPT enabled and disabled. Runtime signals include successful stream open, DMA buffer alignment compliance, async send completion through wait, clean close, and expected `-EOPNOTSUPP` behavior when the feature is disabled.
