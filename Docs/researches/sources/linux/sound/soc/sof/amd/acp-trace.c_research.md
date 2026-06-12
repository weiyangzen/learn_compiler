# Research: sources/linux/sound/soc/sof/amd/acp-trace.c

## Purpose
Provides AMD ACP firmware trace stream initialization and release callbacks for SOF debug tracing.

## Important APIs/Data Structures
Exports `acp_sof_trace_init()` and `acp_sof_trace_release()`. Uses fixed trace stream tag `ACP_LOGGER_STREAM` value 8, `NUM_PAGES` value 16, `struct snd_dma_buffer`, and `struct sof_ipc_dma_trace_params_ext`.

## Control Flow
Trace init reserves stream tag 8, attaches the trace DMA buffer, sets page count, programs ATU PTEs through `acp_dsp_stream_config()`, stores the stream in `adata->dtrace_stream`, and returns tag/address to firmware. Release puts the saved stream back and clears the pointer.

## Dependencies
Depends on ACP stream manager and SOF trace setup in the core.

## Integration Points
Installed as `.trace_init` and `.trace_release` in AMD common ops.

## Risks
Trace uses a fixed stream tag, so conflicts with other consumers of tag 8 would break trace initialization. The fixed 16-page count must match allocated trace buffer sizing.

## Test/Build Signals
Runtime success is visible when firmware trace initializes without warning and releases cleanly during device removal or trace shutdown.
