# Research: sources/linux/include/trace/events/sof_intel.h

## Purpose
This header defines Intel-specific SOF tracepoints for HDA IRQ handling, IPC firmware messages, D0I3C register updates, IRQ IPC checks, DSP PCM positions, stream status, and stream IRQ checks.

## Important APIs/data structures
Generated APIs include `trace_sof_intel_hda_irq`, `trace_sof_intel_ipc_firmware_response`, `trace_sof_intel_ipc_firmware_initiated`, `trace_sof_intel_D0I3C_updated`, `trace_sof_intel_hda_irq_ipc_check`, `trace_sof_intel_hda_dsp_pcm`, `trace_sof_intel_hda_dsp_stream_status`, and `trace_sof_intel_hda_dsp_check_stream_irq`. The firmware IPC template records device name, IPC message, and extension. HDA stream events record stream index, substream direction, position, IRQ status, and stream status.

## Control flow
Intel SOF HDA code emits IRQ events when HDA interrupt sources are handled, IPC template events around firmware message initiation/response, register events when D0I3C is updated, and stream events during PCM position and IRQ status processing. Values are copied immediately from `snd_sof_dev`, `hdac_stream`, `snd_pcm_substream`, or `device` inputs.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<sound/hdaudio.h>`, and the relative SOF audio header `../../../sound/soc/sof/sof-audio.h`. It depends on HDA stream and SOF device structures plus ALSA PCM types.

## Integration points
These events integrate with Intel SOF platform drivers and tracing tools under `sof_intel:*`. They complement generic SOF traces by exposing Intel HDA hardware interrupt and stream state.

## Risks
The relative include path is source-layout sensitive. IRQ and stream tracepoints can be high-frequency. Dynamic strings for source/device names must be valid during assignment. Hardware status fields are raw values, so consumers need platform knowledge to interpret them.

## Test/build signals
Build signals include generated `sof_intel:*` trace metadata with HDA and SOF types available. Runtime signals include IRQ source traces during playback/capture, IPC initiated/response pairs, stream status values matching HDA hardware state, and PCM positions consistent with ALSA stream progress.
