# Research: sources/linux/include/sound/sof/header.h

## Purpose
Provides the common SOF IPC3 message framing ABI: global message types, command-type bit fields, reply/error payloads, compound messages, UUID layout, and memory-allocation descriptors.

## Important APIs/Data Structures
- Structures: `sof_ipc_hdr`, `sof_ipc_cmd_hdr`, `sof_ipc_reply`, `sof_ipc_compound_hdr`, `sof_ipc_dsp_oops_arch_hdr`, `sof_ipc_dsp_oops_plat_hdr`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_HEADER_H__`, `SOF_GLB_TYPE_SHIFT`, `SOF_GLB_TYPE_MASK`, `SOF_GLB_TYPE`, `SOF_CMD_TYPE_SHIFT`, `SOF_CMD_TYPE_MASK`, `SOF_CMD_TYPE`, `SOF_IPC_GLB_REPLY`, `SOF_IPC_GLB_COMPOUND`, `SOF_IPC_GLB_TPLG_MSG`, `SOF_IPC_GLB_PM_MSG`, `SOF_IPC_GLB_COMP_MSG`, `SOF_IPC_GLB_STREAM_MSG`, `SOF_IPC_FW_READY`, and 59 more.

## Control Flow
IPC3 messages use a 32-bit command word composed from a global type and command type, followed by a `sof_ipc_hdr`-based payload. Hosts send topology, stream, DAI, PM, probe, debug, and test requests and receive `sof_ipc_reply` or typed replies using the same header conventions.

## Dependencies
Direct includes: `<linux/types.h>`, `<uapi/sound/sof/abi.h>`.

## Integration Points
Included by most SOF IPC3 headers in this group, so changes here affect every IPC payload layout and command constant used by SOF host and firmware sides.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. The large macro surface increases the chance of name collisions or stale constants when synchronized with hardware documentation.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
