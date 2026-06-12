# Research: sources/linux/include/trace/events/sof.h

## Purpose
This header defines Sound Open Firmware core tracepoints for widget lifecycle, stream position reporting, PCM pointer positions, stream-position IPC reception, and IPC4 firmware configuration.

## Important APIs/data structures
Generated APIs include `trace_sof_widget_setup`, `trace_sof_widget_free`, `trace_sof_ipc3_period_elapsed_position`, `trace_sof_pcm_pointer_position`, `trace_sof_stream_position_ipc_rx`, and `trace_sof_ipc4_fw_config`. The `sof_widget_template` event class records widget name and use count. Stream events record device name, host position, DAI position, wallclock, PCM ID, stream direction, DMA position, DAI position, firmware config key, and value.

## Control flow
SOF core code emits widget setup/free events as DAPM-style widgets are activated or released. IPC3 position and PCM pointer events are emitted during audio position tracking. The IPC receive event marks incoming position messages, and the IPC4 config event records firmware configuration key/value updates.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<linux/types.h>`, `<sound/sof/stream.h>`, and the relative SOF audio header `../../../sound/soc/sof/sof-audio.h`. It depends on `struct snd_sof_widget`, `struct snd_sof_dev`, `struct sof_ipc_stream_posn`, `struct snd_sof_pcm`, and ALSA PCM substream types.

## Integration points
The tracepoints integrate with SOF audio drivers, ALSA debugging, ftrace/perf/BPF, and firmware IPC diagnostics. Device names and PCM IDs allow traces to be correlated with specific audio devices and streams.

## Risks
The relative include path ties this trace header to the kernel source layout. String fields depend on widget/device/config key lifetime during assignment. Position traces may be high-frequency during playback/capture and can affect timing if heavily enabled.

## Test/build signals
Build signals include successful inclusion from SOF code and generated `sof:*` event metadata. Runtime signals include widget setup/free pairs, position updates with monotonic or plausible host/DAI values, and IPC4 config traces when firmware configuration is applied.
