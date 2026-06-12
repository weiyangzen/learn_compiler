# Research: sources/linux/include/sound/sof/control.h

## Purpose
Defines SOF IPC3 mixer/control ABI objects: channel maps, value containers, control types, get/set commands, binary/blob data, and component-event notifications.

## Important APIs/Data Structures
- Structures: `sof_ipc_ctrl_value_chan`, `sof_ipc_ctrl_value_comp`, `sof_ipc_ctrl_data`, `sof_ipc_reply`, `sof_ipc_host_buffer`, `sof_ipc_comp_event`, `sof_abi_hdr`.
- Enums: `sof_ipc_chmap`, `sof_ipc_ctrl_type`, `sof_ipc_ctrl_cmd`, `sof_ipc_ctrl_event_type`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_CONTROL_H__`.

## Control Flow
ALSA kcontrols marshal channel/value arrays into `sof_ipc_ctrl_data` and choose get/set or notification commands. Firmware returns or consumes the same layout; event payloads report component control activity back to the host.

## Dependencies
Direct includes: `<uapi/sound/sof/header.h>`, `<sound/sof/header.h>`.

## Integration Points
Connects ALSA controls and SOF topology-defined controls to firmware-side component controls; depends on both public SOF UAPI header data and the internal SOF IPC header.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
