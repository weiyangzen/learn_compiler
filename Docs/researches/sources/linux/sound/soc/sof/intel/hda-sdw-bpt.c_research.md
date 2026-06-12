# Research: sources/linux/sound/soc/sof/intel/hda-sdw-bpt.c

## Purpose
This file implements HDaudio DMA helpers for SoundWire BPT/BRA transfers. It prepares paired TX/RX HDA streams, optionally programs IPC4 CHAIN DMA when a DSP is active, maps SoundWire stream channels, starts transfers asynchronously, waits for IOC completion and flush, and tears down DMA resources.

## Important APIs and Data Structures
- `hda_sdw_bpt_get_buf_size_alignment()` computes buffer alignment from requested DMA bandwidth, 192 kHz BPT frequency, 32-bit samples, and 64-byte FIFO alignment.
- `hda_sdw_bpt_open()` prepares playback and capture streams and maps PDI0/PDI1 channel windows.
- `hda_sdw_bpt_send_async()` starts TX then RX DMA.
- `hda_sdw_bpt_wait()` waits for both stream completions and disables both DMAs.
- `hda_sdw_bpt_close()` deprepares RX and TX streams.
- `chain_dma_trigger()` builds IPC4 `SOF_IPC4_GLB_CHAIN_DMA` messages for allocate/run, pause, and reset.

## Control Flow
Open computes channel counts from bandwidth, prepares a paired playback stream and paired capture stream with `hda_data_stream_prepare()`, optionally boots firmware on demand, sets HDA formats for 192 kHz transfer, decouples host/link DMA, and maps SoundWire PCMSyCM channels through `hdac_bus_eml_sdw_map_stream_ch()`. Send starts host DMA with `hda_cl_trigger()`, then, when DSP is present, allocates/enables CHAIN DMA and starts the extended stream. Wait blocks on each stream's `ioc` completion, polls the HDA position until it returns to zero, disables RX then TX, and reports the first error. Close releases CHAIN DMA resources, clears playback stream IDs from the SoundWire hlink, and returns streams/buffers through the common data-stream cleanup path.

## Dependencies
The file depends on SOF IPC4 private structures, HDA data-stream helpers, HDA multi-link SoundWire helpers, ALSA DMA buffers, and public `<sound/hda-sdw-bpt.h>` declarations. It assumes `hda_dsp_stream_init()` populated playback/capture stream counts for IPC4 CHAIN DMA host/link IDs.

## Integration Points
This module exports `SND_SOC_SOF_INTEL_HDA_SDW_BPT` helpers for SoundWire BPT users. It uses the HDA common namespace for stream preparation and the HDA multi-link namespace for SoundWire link/channel mapping. On newer platforms with on-demand DSP boot, it coordinates with `snd_sof_boot_dsp_firmware()` before using CHAIN DMA.

## Risks
TX and RX setup/teardown are asymmetric in several paths, so cleanup ordering is important to avoid leaked streams or stale SoundWire stream IDs. Channel count derives from bandwidth and can become zero only if callers pass zero bandwidth; downstream `GENMASK(num_channels - 1, 0)` would then be unsafe. Completion waits use a generous 3 s timeout but also poll positions for up to that many milliseconds per direction. CHAIN DMA is IPC4-only; non-IPC4 active-DSP use returns `-EOPNOTSUPP`.

## Test and Build Signals
Build validation requires HDA common and HDA multi-link namespace imports. Runtime signals include successful paired stream allocation, SoundWire channel-map debug logs, IPC4 CHAIN DMA messages, `ioc` completion from HDA stream interrupts, and timeout logs showing TX/RX positions. Tests should cover DSP-less mode, on-demand DSP boot, TX prepare failure cleanup, RX prepare failure cleanup, async-start failure cleanup, and close after partial failure.
