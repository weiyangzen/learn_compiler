# Research: sources/linux/include/sound/sof/ipc4/header.h

## Purpose
Defines the SOF IPC4 protocol command header layout, type/target/instance bit fields, global and module message constants, audio-format descriptors, base firmware parameters, notifications, debug slots, and extended module-init objects.

## Important APIs/Data Structures
- Structures: `sof_ipc4_msg`, `sof_ipc4_tuple`, `sof_ipc4_audio_format`, `sof_ipc4_base_module_cfg`, `sof_ipc4_fw_version`, `sof_ipc4_dx_state_info`, `sof_ipc4_intel_mic_privacy_cap`, `sof_ipc4_notify_resource_data`, `sof_ipc4_notify_module_data`, `sof_ipc4_module_init_ext_init`, `sof_ipc4_module_init_ext_object`, `sof_ipc4_mod_init_ext_dp_memory_data`.
- Enums: `sof_ipc4_msg_target`, `sof_ipc4_global_msg`, `sof_ipc4_msg_dir`, `sof_ipc4_pipeline_state`, `sof_ipc4_channel_config`, `sof_ipc4_interleaved_style`, `sof_ipc4_sample_type`, `sof_ipc4_module_type`, and 5 more.
- Key macros/constants include `__INCLUDE_SOUND_SOF_IPC4_HEADER_H__`, `SOF_IPC4_MSG_MAX_SIZE`, `SOF_IPC4_MSG_TARGET_SHIFT`, `SOF_IPC4_MSG_TARGET_MASK`, `SOF_IPC4_MSG_TARGET`, `SOF_IPC4_MSG_IS_MODULE_MSG`, `SOF_IPC4_MSG_DIR_SHIFT`, `SOF_IPC4_MSG_DIR_MASK`, `SOF_IPC4_MSG_DIR`, `SOF_IPC4_MSG_TYPE_SHIFT`, `SOF_IPC4_MSG_TYPE_MASK`, `SOF_IPC4_MSG_TYPE_SET`, `SOF_IPC4_MSG_TYPE_GET`, `SOF_IPC4_GLB_PIPE_INSTANCE_SHIFT`, and 141 more.

## Control Flow
IPC4 callers compose a primary and optional extension word using the macros in this header. Global requests target firmware services such as library loading, pipeline lifecycle, DMA control, and hardware configuration; module requests target module instances and carry base-module or extended parameter payloads. Notifications are decoded from message type and notification fields.

## Dependencies
Direct includes: `<linux/types.h>`, `<uapi/sound/sof/abi.h>`.

## Integration Points
Serves as the central ABI for IPC4 SOF drivers and firmware; it intersects with topology parsing, audio-format negotiation, library loading, debug-log discovery, resource notifications, and module event reporting.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. The large macro surface increases the chance of name collisions or stale constants when synchronized with hardware documentation. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
