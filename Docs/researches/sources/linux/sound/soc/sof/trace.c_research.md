# Research: sources/linux/sound/soc/sof/trace.c

## Purpose
This file provides the generic SOF firmware tracing wrapper. It hides IPC-version-specific tracing behind the `sof_ipc_fw_tracing_ops` table.

## Important APIs/Data Structures
The exported internal APIs are `sof_fw_trace_init`, `sof_fw_trace_free`, `sof_fw_trace_fw_crashed`, `sof_fw_trace_suspend`, and `sof_fw_trace_resume`. They operate on `struct snd_sof_dev` and the IPC operation table member `fw_tracing`.

## Control Flow
Initialization queries the IPC ops for firmware tracing support. If absent, it logs that tracing is unavailable, clears `fw_trace_is_supported`, and succeeds. Other entry points return immediately when tracing is unsupported; otherwise they call the corresponding IPC-specific callback.

## Dependencies
It depends on SOF private device state, IPC ops, PM message types, and device logging.

## Integration Points
SOF probe, suspend/resume, crash handling, and cleanup paths call these wrappers without needing to know IPC3 versus IPC4 tracing details.

## Risks
`sof_fw_trace_suspend` assumes a suspend callback exists when tracing is supported, while other paths check optional callbacks. IPC tracing implementations must set `fw_trace_is_supported` coherently during init.

## Test/Build Signals
Runtime checks include tracing disabled by absent ops, tracing enabled with init/free, crash notification, and suspend/resume across firmware tracing backends.
