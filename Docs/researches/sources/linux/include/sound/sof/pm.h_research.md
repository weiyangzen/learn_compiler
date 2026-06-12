# Research: sources/linux/include/sound/sof/pm.h

## Purpose
Defines SOF IPC3 power-management payloads for DSP context save/restore regions, core configuration, and clock/power gate operations.

## Important APIs/Data Structures
- Structures: `sof_ipc_pm_ctx_elem`, `sof_ipc_hdr`, `sof_ipc_pm_ctx`, `sof_ipc_cmd_hdr`, `sof_ipc_host_buffer`, `sof_ipc_pm_core_config`, `sof_ipc_pm_gate`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_PM_H__`.

## Control Flow
Suspend/resume and runtime PM code exchanges context metadata and core/gate commands with firmware so DSP state can be preserved or reconfigured.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Used by SOF PM handlers and firmware power-management IPC handlers.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
