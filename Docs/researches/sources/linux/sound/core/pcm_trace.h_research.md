# Research: sources/linux/sound/core/pcm_trace.h

## Purpose

`pcm_trace.h` defines tracepoints for ALSA PCM runtime pointer and XRUN debugging. It records hardware pointer updates, XRUN events, pointer error diagnostics, and application pointer changes for builds that enable PCM XRUN debug support.

## Important APIs/Data Structures

- `TRACE_SYSTEM` is `snd_pcm`, and `TRACE_INCLUDE_FILE` is `pcm_trace`.
- `TRACE_EVENT(hwptr)` captures interrupt-vs-position context, card/device/substream identifiers, stream direction, reported position, period size, buffer size, old hardware pointer, and hardware pointer base.
- `TRACE_EVENT(xrun)` captures the PCM identity and buffer geometry at XRUN time.
- `TRACE_EVENT(hw_ptr_error)` captures the PCM identity and a string reason for pointer accounting errors.
- `TRACE_EVENT(applptr)` captures application pointer old/new values plus current availability, period size, and buffer size.

## Control Flow

This header is included by `pcm_lib.c` with `CREATE_TRACE_POINTS` when `CONFIG_SND_PCM_XRUN_DEBUG` is enabled. Pointer update code emits `hwptr` after driver pointer normalization, XRUN handling emits `xrun`, hardware-pointer anomaly paths emit `hw_ptr_error`, and `pcm_lib_apply_appl_ptr()` emits `applptr` after successful application pointer changes.

## Dependencies

The header depends on Linux tracepoint infrastructure and ALSA PCM structures. It expects `substream->pcm`, `substream->runtime`, `runtime->status`, and buffer geometry fields to be valid when events are emitted.

## Integration Points

- `pcm_lib.c` is the producer of all tracepoints in this header.
- Kernel tracing tools can subscribe to `snd_pcm:hwptr`, `snd_pcm:xrun`, `snd_pcm:hw_ptr_error`, and `snd_pcm:applptr` to debug underruns, overruns, lost interrupts, invalid driver pointer values, and user-space pointer movement.
- The tracepoints complement optional printk/stack-dump behavior controlled by per-stream `xrun_debug` flags.

## Risks

- The tracepoint format exposes rapidly changing runtime state; consumers should treat it as diagnostic telemetry, not a stable synchronization interface.
- Event emission assumes runtime pointer fields are initialized and protected by the relevant stream lock in calling code.
- High-frequency hardware pointer tracing can generate large trace volume on low-period streams.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_SND_PCM_XRUN_DEBUG` and no duplicate tracepoint definitions. Runtime signals include `snd_pcm:hwptr` events during period elapsed or status hwsync, `snd_pcm:applptr` events during read/write or sync pointer updates, `snd_pcm:xrun` on forced underrun/overrun, and `snd_pcm:hw_ptr_error` when a test driver reports invalid or inconsistent positions.
