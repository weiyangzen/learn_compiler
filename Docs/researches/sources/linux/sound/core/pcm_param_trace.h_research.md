# Research: sources/linux/sound/core/pcm_param_trace.h

## Purpose

`pcm_param_trace.h` defines tracepoints for ALSA PCM hardware-parameter refinement. These tracepoints record how mask and interval parameters change while `pcm_native.c` applies static constraints and dependency rules.

## Important APIs/Data Structures

- `TRACE_SYSTEM` is `snd_pcm`.
- `HW_PARAM_ENTRY()` and `hw_param_labels` map `SNDRV_PCM_HW_PARAM_*` enum values to printable names.
- `TRACE_EVENT(hw_mask_param)` captures card, device, subdevice, direction, parameter type, rule index, total rule count, and previous/current mask bits.
- `TRACE_EVENT(hw_interval_param)` captures card, device, subdevice, direction, parameter type, rule index, total rule count, and previous/current interval fields: min, max, open flags, integer flag, and empty flag.
- The trace header sets `TRACE_INCLUDE_PATH` to the local directory, `TRACE_INCLUDE_FILE` to `pcm_param_trace`, and includes `trace/define_trace.h` outside the include guard as required by Linux tracepoint headers.

## Control Flow

This header contributes compile-time tracepoint definitions. When `pcm_native.c` is built with `CONFIG_SND_DEBUG`, it defines `CREATE_TRACE_POINTS` before including this header, causing the tracepoint storage and functions to be emitted. Constraint code checks `trace_hw_mask_param_enabled()` and `trace_hw_interval_param_enabled()` before copying old values, then emits events after a constraint or rule changes a parameter.

## Dependencies

The header depends on Linux tracepoint infrastructure and ALSA PCM hardware-parameter definitions. It expects callers to pass valid `struct snd_pcm_substream`, `struct snd_mask`, and `struct snd_interval` pointers. It is only active through the build configuration path in `pcm_native.c`; otherwise tracing macros are stubbed there.

## Integration Points

- `pcm_native.c` emits `hw_mask_param` from direct mask constraint refinement and rule-driven mask updates.
- `pcm_native.c` emits `hw_interval_param` from interval constraint refinement and rule-driven interval updates.
- Kernel tracing tools can subscribe to the `snd_pcm` trace system to inspect why a requested hardware parameter set was narrowed or rejected.

## Risks

- Trace events copy fixed-size mask arrays and interval fields, so caller-provided pointers must remain valid for the duration of the tracepoint call.
- The label list must stay synchronized with ALSA hardware parameter enum names; missing labels reduce trace readability.
- Trace overhead is low when disabled, but enabled tracing can expose high-volume parameter-refinement paths during applications that probe many configurations.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_SND_DEBUG` and tracepoint generation without duplicate `CREATE_TRACE_POINTS` definitions. Runtime signals include visible `snd_pcm:hw_mask_param` and `snd_pcm:hw_interval_param` events during `SNDRV_PCM_IOCTL_HW_REFINE` or `HW_PARAMS`, with rule indices and before/after values matching parameter narrowing.
