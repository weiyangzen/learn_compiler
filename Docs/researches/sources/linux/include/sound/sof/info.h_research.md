# Research: sources/linux/include/sound/sof/info.h

## Purpose
Defines SOF firmware-ready, version, extended-data, memory-window, compiler, probe-support, and user-ABI version payloads.

## Important APIs/Data Structures
- Structures: `sof_ipc_fw_version`, `sof_ipc_hdr`, `sof_ipc_fw_ready`, `sof_ipc_cmd_hdr`, `sof_ipc_ext_data_hdr`, `sof_ipc_window_elem`, `sof_ipc_window`, `sof_ipc_cc_version`, `sof_ipc_probe_support`, `sof_ipc_user_abi_version`.
- Enums: `sof_ipc_ext_data`, `sof_ipc_region`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_INFO_H__`, `SOF_IPC_MAX_ELEMS`, `SOF_IPC_INFO_BUILD`, `SOF_IPC_INFO_LOCKS`, `SOF_IPC_INFO_LOCKSV`, `SOF_IPC_INFO_GDB`, `SOF_IPC_INFO_D3_PERSISTENT`, `SOF_FW_VER`.

## Control Flow
After boot, firmware emits `sof_ipc_fw_ready`; the host checks version/ABI and then walks optional extended data records to discover debug windows, compiler info, and capabilities.

## Dependencies
Direct includes: `<sound/sof/header.h>`, `<sound/sof/stream.h>`.

## Integration Points
Included by SOF boot/diagnostic paths and shares stream constants for some information payloads.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
