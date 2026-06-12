# Research: sources/linux/include/sound/sof/stream.h

## Purpose
Defines SOF IPC3 stream and PCM parameters, supported rate/format flags, host buffer descriptors, trigger/stream commands, and stream-position reporting.

## Important APIs/Data Structures
- Structures: `sof_ipc_host_buffer`, `sof_ipc_hdr`, `sof_ipc_stream_params`, `sof_ipc_pcm_params`, `sof_ipc_cmd_hdr`, `sof_ipc_pcm_params_reply`, `sof_ipc_reply`, `sof_ipc_stream`, `sof_ipc_stream_posn`.
- Enums: `sof_ipc_frame`, `sof_ipc_buffer_format`, `sof_ipc_stream_direction`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_STREAM_H__`, `SOF_IPC_MAX_CHANNELS`, `SOF_RATE_8000`, `SOF_RATE_11025`, `SOF_RATE_12000`, `SOF_RATE_16000`, `SOF_RATE_22050`, `SOF_RATE_24000`, `SOF_RATE_32000`, `SOF_RATE_44100`, `SOF_RATE_48000`, `SOF_RATE_64000`, `SOF_RATE_88200`, `SOF_RATE_96000`, and 17 more.

## Control Flow
During ALSA PCM setup the host sends `sof_ipc_pcm_params` containing `sof_ipc_stream_params`; firmware replies with buffer sizing and later reports `sof_ipc_stream_posn` for host/DAI/wallclock synchronized positions.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Used by SOF PCM paths, trace DMA position reporting, and topology components that need frame formats or channel/rate constraints.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
