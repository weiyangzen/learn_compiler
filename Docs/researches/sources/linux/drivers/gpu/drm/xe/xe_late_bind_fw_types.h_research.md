# Research: sources/linux/drivers/gpu/drm/xe/xe_late_bind_fw_types.h

## Purpose
`xe_late_bind_fw_types.h` defines the state used by Xe late-bind firmware loading and communication with the MEI late-bind component.

## Important APIs/Data Structures
`enum xe_late_bind_fw_id` currently defines `XE_LB_FW_FAN_CONTROL` and `XE_LB_FW_MAX_ID`. `struct xe_late_bind_fw` stores firmware ID, blob path, MEI payload type and flags, copied payload pointer and size, upload work item, and parsed GSC manifest version.

`struct xe_late_bind_component` stores the MEI device and `intel_lb_component_ops`. `struct xe_late_bind` owns the component binding, firmware array, ordered workqueue, `component_added` state, and `disable` flag. `XE_LB_MAX_PAYLOAD_SIZE` caps payloads at 4 KiB.

## Control Flow
The implementation initializes each `xe_late_bind_fw`, then queues its `work` when a payload exists and the component has been added. Component bind/unbind updates `struct xe_late_bind_component`, and removal tears down the workqueue and component registration.

## Dependencies
The header includes Linux iosys-map, mutex, types, workqueue, and `xe_uc_fw_abi.h` for `struct gsc_version`. It references `struct device`, `struct workqueue_struct`, and Intel late-bind component ops through included or transitive declarations.

## Integration Points
`struct xe_device` embeds `struct xe_late_bind`; `xe_late_bind_fw.c` uses `container_of()` to move from firmware and late-bind objects back to `xe_device`. MEI component callbacks use the component fields to call `push_payload()`.

## Risks
The payload pointer is `const u8 *` but allocated with DRM-managed writable memory and later freed through `drmm_kfree()` on permanent upload failure. The `disable` flag suppresses reloads but does not destroy payload state. Adding new firmware IDs requires updating the mapping arrays in the C file.

## Test/Build Signals
Compile-time signals include correct sizing of the firmware array against `XE_LB_FW_MAX_ID` and availability of `struct gsc_version`. Runtime tests should validate that the path, type, flags, and payload fields are populated before queueing work.
