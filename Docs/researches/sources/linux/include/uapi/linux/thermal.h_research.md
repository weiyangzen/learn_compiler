# Research: sources/linux/include/uapi/linux/thermal.h

## Purpose
`thermal.h` defines the thermal generic-netlink family constants and enums. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `thermal_device_mode, thermal_trip_type, thermal_genl_attr, thermal_genl_sampling, thermal_genl_event, thermal_genl_cmd`; ioctl or command macros `none declared in this header`; and notable constants/attributes `THERMAL_NAME_LENGTH, THERMAL_THRESHOLD_WAY_UP, THERMAL_THRESHOLD_WAY_DOWN, THERMAL_GENL_FAMILY_NAME, THERMAL_GENL_VERSION, THERMAL_GENL_SAMPLING_GROUP_NAME, THERMAL_GENL_EVENT_GROUP_NAME, THERMAL_GENL_ATTR_MAX, THERMAL_GENL_SAMPLING_MAX, THERMAL_GENL_EVENT_MAX, THERMAL_GENL_CMD_MAX`.
The header exposes 12 preprocessor definitions, 6 named struct/union/enum references, and 70 enum entries or anonymous-enum constants detected from the file.

## Control flow
thermal clients parse event/sampling multicast groups and commands for zone creation/deletion, trip changes, cooling device updates, governor changes, temperature changes, and threshold events using THERMAL_GENL_* attributes. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: none in this header; it relies on surrounding UAPI include context and literal constants.

## Integration points
standalone UAPI consumed by thermal daemons and kernel thermal generic-netlink handlers. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
events are asynchronous and attribute sets vary by command; tools must use enum maxima and not rely on fixed ordering beyond netlink policy. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/thermal.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
