# Research: sources/linux/include/sound/sof/debug.h

## Purpose
Defines SOF IPC3 debug memory-usage reporting structures and memory-zone identifiers.

## Important APIs/Data Structures
- Structures: `sof_ipc_dbg_mem_usage_elem`, `sof_ipc_dbg_mem_usage`, `sof_ipc_reply`.
- Enums: `sof_ipc_dbg_mem_zone`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_DEBUG_H__`.

## Control Flow
A debug request asks firmware to return `sof_ipc_dbg_mem_usage`, which contains per-zone `sof_ipc_dbg_mem_usage_elem` counters for used/free memory.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Used by SOF debugfs or diagnostic code that needs firmware memory accounting.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
