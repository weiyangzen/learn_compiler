# Research: sources/linux/sound/soc/sof/ipc3-dtrace.c

## Purpose
This file implements IPC3 firmware DMA tracing support. It allocates trace DMA buffers, exposes debugfs trace/filter files, sends trace configuration IPCs, tracks firmware write offsets, and handles suspend/resume/crash cleanup.

## Important APIs/data structures
The public ops object is `ipc3_dtrace_ops`; `ipc3_dtrace_posn_update()` is exported through `ipc3-priv.h`. `enum sof_dtrace_state` tracks disabled, stopped, initializing, and enabled states. `struct sof_dtrace_priv` owns trace data/page-table DMA buffers, page count, waitqueue, host offset, error/drain flags, and state. Trace filter helpers parse semicolon-separated filter strings into `struct sof_ipc_trace_filter_elem`.

## Control flow
Initialization rejects non-IPC3 devices, allocates private state and DMA buffers, creates a compressed page table, creates debugfs files on first boot, initializes the waitqueue, and enables tracing. Enable sends `SOF_IPC_TRACE_DMA_PARAMS` or `_EXT` depending on firmware ABI, initializes platform host tracing, starts the host trigger, and marks tracing enabled. Debugfs read waits until firmware position updates advance `host_offset`, handles wraparound, syncs DMA for CPU, and copies trace bytes to userspace. Release/suspend stops host tracing, optionally sends `TRACE_DMA_FREE` for ABI >= 3.20, drains readers, and frees DMA on final free.

## Dependencies
The file depends on debugfs, DMA allocation/sync APIs, waitqueues, user-copy helpers, runtime PM, SOF utility/page-table helpers, IPC3 private trace host wrappers, and firmware ABI version fields.

## Integration points
`ipc3_ops.fw_tracing` points at `ipc3_dtrace_ops`. IPC3 trace RX messages call `ipc3_dtrace_posn_update()`. Platform-specific `trace_init`, `trace_trigger`, and `trace_release` callbacks are invoked through wrappers in `ipc3-priv.h`.

## Risks
Trace reads block until position updates or errors; missing firmware updates can stall readers. ABI-dependent command selection must match firmware capabilities. DMA buffer/page-table allocation failures disable tracing. Filter parsing can reject malformed input and the function leaks no persistent state, but failed parse paths must free temporary buffers.

## Test/build signals
Build signals include debugfs, DMA, and IPC3 trace ops compiling. Runtime signals include `trace` and `filter` debugfs files, successful DMA trace IPCs, advancing host offsets after firmware messages, readable trace output, overflow logs when firmware reports overflow, and clean suspend/resume tracing.
