# Research: sources/linux/sound/soc/sof/intel/hda-trace.c

## Purpose
This file wires SOF firmware tracing to an HDA DMA stream. It prepares a capture stream for the trace buffer, initializes SOF DMA trace metadata, releases the stream, and forwards trace trigger commands.

## Important APIs and Data Structures
- `hda_dsp_trace_init()` prepares the stream with `hda_dsp_stream_hw_params()`, stores DMA trace state through `snd_sof_init_trace_ipc()`, and returns the stream tag.
- `hda_dsp_trace_release()` resets and returns the trace stream through `hda_dsp_stream_hw_free()` and `hda_dsp_stream_put()`.
- `hda_dsp_trace_trigger()` calls `hda_dsp_stream_trigger()` for the trace stream.
- `hda_dsp_trace_prepare()` is the internal stream hardware setup helper for the DMA buffer.

## Control Flow
Initialization allocates a capture HDA stream with `hda_dsp_stream_get()`, configures it for the fixed trace stream format and DMA buffer size, and registers trace IPC metadata with the SOF core. If preparation fails, the stream is put back immediately. Release resets hardware state, releases the stream tag, and clears the SOF trace stream pointer. Triggering uses the same HDA start/stop path as PCM streams.

## Dependencies
The code depends on HDA stream helpers and SOF trace IPC setup declared through `hda.h` and SOF core headers. It relies on a valid `snd_dma_buffer` owned by the caller and a `struct hdac_ext_stream` stored in `sdev->dtrace_stream`.

## Integration Points
Platform DSP ops use these helpers as the HDA implementation of SOF DMA tracing. The trace stream shares the same stream pool and interrupt handling as PCM and data streams, so it integrates with `hda-stream.c` allocation, BDL setup, trigger, and cleanup paths.

## Risks
Trace capture consumes a normal HDA capture stream, so systems with few capture streams can fail trace init. Cleanup must run after partial initialization to avoid leaked stream tags. Trace buffer size and format are fixed by HDA trace expectations; mismatches with firmware trace configuration would result in missing or corrupt trace data.

## Test and Build Signals
Build signals include exported symbol linkage in `SND_SOC_SOF_INTEL_HDA_COMMON`. Runtime tests should enable SOF DMA trace, confirm a stream tag is assigned, start/stop tracing, collect trace data, and ensure release frees the stream for later PCM/capture use.
