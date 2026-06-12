# Research: sources/linux/sound/soc/sof/intel/hda-stream.c

## Purpose
This file implements the low-level HDA stream engine used by SOF on Intel HDaudio platforms. It allocates stream descriptors, programs buffer descriptor lists, handles host DMA start/stop/reset, manages SPIB and position reporting, processes stream interrupts, and provides generic data-stream helpers for firmware/library/data transfers.

## Important APIs and Data Structures
- `sof_hda_position_quirk` selects position source: legacy Skylake flow, DPIB registers, or DPIB DDR position buffer.
- `hda_dsp_stream_init()` allocates position buffers, CORB/RIRB buffers, per-stream BDL buffers, and `struct sof_intel_hda_stream` wrappers.
- `hda_dsp_stream_get()`, `hda_dsp_stream_pair_get()`, `hda_dsp_stream_put()`, and `hda_dsp_stream_pair_put()` reserve and release host/link stream resources.
- `hda_dsp_stream_hw_params()` and `hda_dsp_stream_hw_free()` program and reset stream descriptors.
- `hda_dsp_stream_trigger()` starts/stops DMA and controls per-stream interrupts.
- `hda_dsp_stream_get_position()`, `hda_dsp_get_stream_llp()`, and `hda_dsp_get_stream_ldp()` expose position counters.
- `hda_data_stream_prepare()` and `hda_data_stream_cleanup()` support non-PCM DMA users.

## Control Flow
Probe-time setup reads `GCAP`, derives capture/playback stream counts, allocates shared DMA buffers, creates stream objects, assigns stream tags and directions, precomputes PP/SPIB/FIFO addresses, and stores IPC4 stream counts for CHAIN DMA. A stream allocation scans `bus->stream_list` under `reg_lock`, skips reserved or locked streams, marks the stream opened, and may disable DMI L1 for incompatible streams on pre-ACE hardware.

Hardware setup clears and resets the stream, builds BDL entries from SG DMA memory, writes stream tag, cyclic buffer length, format, LVI, BDL addresses, position buffer base, interrupt masks, and playback FIFO size. Trigger starts or stops DMA and polls the run bit. The threaded interrupt handler loops over HDA interrupt status, clears stream status, completes non-audio DMA `ioc`, notifies ALSA PCM periods when IPC position is not used, and updates compressed stream byte counters.

## Dependencies
The implementation depends on HDaudio core types, SOF MMIO helpers, ALSA DMA allocation, SOF IPC4 private stream counts, ASoC DPCM traversal for LLP, codec RIRB helpers, and tracepoints. It uses `HDA_DSP_*` register definitions from `hda.h` and HDaudio PP/SPIB register definitions from `<sound/hda_register.h>`.

## Integration Points
PCM callbacks in `hda-pcm.c`, probes in `hda-probes.c`, BPT in `hda-sdw-bpt.c`, firmware loaders, and trace setup all consume these helpers. `hda.c` calls `hda_dsp_stream_init()` during probe and `hda_dsp_stream_free()` during removal. IRQ dispatch in `hda.c` calls `hda_dsp_check_stream_irq()` and `hda_dsp_stream_threaded_handler()`.

## Risks
This file is sensitive to hardware sequencing: reset, PPCTL coupling, format writes, BDL programming, and interrupt masks must happen in the expected order. BDL setup must respect entry limits and 4 KiB boundary alignment when required. Stream get/put controls DMI L1 globally, so missed releases can leave L1 disabled. Position quirks can affect xrun behavior and pointer accuracy. Non-audio data-stream cleanup must match `persistent_buffer` and `pair` usage to avoid DMA leaks or locked link streams.

## Test and Build Signals
Build coverage should validate exported symbols and tracepoint references. Runtime signals include `GCAP` stream counts, stream allocation failures, reset/run poll timeouts, BDL entry overflow errors, interrupt completions, PCM period elapsed callbacks, compressed fragment elapsed callbacks, and correct pointer behavior under all `position_quirk` values. Stress tests should include simultaneous playback/capture, firmware data transfers, no-period-wakeup streams, and stream exhaustion.
