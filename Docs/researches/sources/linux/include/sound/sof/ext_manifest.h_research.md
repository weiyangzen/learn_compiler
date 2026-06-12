# Research: sources/linux/include/sound/sof/ext_manifest.h

## Purpose
Defines legacy SOF extended manifest element types and payload headers for firmware metadata beyond the base firmware image header.

## Important APIs/Data Structures
- Structures: `sof_ext_man_header`, `sof_ext_man_elem_header`, `sof_ext_man_fw_version`, `sof_ipc_fw_version`, `sof_ext_man_window`, `sof_ipc_window`, `sof_ext_man_cc_version`, `sof_ipc_cc_version`, `ext_man_dbg_abi`, `sof_ipc_user_abi_version`, `sof_config_elem`, `sof_ext_man_config_data`.
- Enums: `sof_ext_man_elem_type`, `config_elem_type`.
- Key macros/constants include `__SOF_FIRMWARE_EXT_MANIFEST_H__`, `SOF_EXT_MAN_MAGIC_NUMBER`, `SOF_EXT_MAN_BUILD_VERSION`, `SOF_EXT_MAN_VERSION_INCOMPATIBLE`, `SOF_EXT_MAN_VERSION`.

## Control Flow
Firmware loading code walks a manifest header and typed elements such as window descriptors, compiler info, platform config, and CSE/VSS metadata before loading the main firmware.

## Dependencies
Direct includes: `<linux/bits.h>`, `<linux/compiler.h>`, `<linux/types.h>`, `<sound/sof/info.h>`.

## Integration Points
Part of the firmware loader ABI; it feeds SOF boot-time capability discovery and platform-specific authentication/loading paths.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
