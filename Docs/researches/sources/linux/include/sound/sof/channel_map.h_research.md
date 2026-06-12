# Research: sources/linux/include/sound/sof/channel_map.h

## Purpose
Defines IPC objects for mapping logical stream channels to physical slots or streams.

## Important APIs/Data Structures
- Structures: `sof_ipc_channel_map`, `sof_ipc_stream_map`, `sof_ipc_cmd_hdr`.
- Key macros/constants include `__IPC_CHANNEL_MAP_H__`.

## Control Flow
Control or topology code fills a `sof_ipc_channel_map` and wraps it in `sof_ipc_stream_map` so firmware can route channel indexes consistently.

## Dependencies
Direct includes: `<uapi/sound/sof/header.h>`, `<sound/sof/header.h>`.

## Integration Points
Depends on SOF headers and complements stream/control topology data when channel routing needs an explicit ABI object.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
