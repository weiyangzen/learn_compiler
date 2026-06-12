# Research: sources/linux/include/uapi/linux/surface_aggregator/cdev.h

## Purpose
`cdev.h` defines the Microsoft Surface System Aggregator Module character-device ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `ssam_cdev_request_flags, ssam_cdev_request, ssam_cdev_notifier_desc, ssam_cdev_event_desc, ssam_cdev_event`; ioctl or command macros `SSAM_CDEV_REQUEST, SSAM_CDEV_NOTIF_REGISTER, SSAM_CDEV_NOTIF_UNREGISTER, SSAM_CDEV_EVENT_ENABLE, SSAM_CDEV_EVENT_DISABLE`; and notable constants/attributes `SSAM_CDEV_REQUEST, SSAM_CDEV_NOTIF_REGISTER, SSAM_CDEV_NOTIF_UNREGISTER, SSAM_CDEV_EVENT_ENABLE, SSAM_CDEV_EVENT_DISABLE`.
The header exposes 6 preprocessor definitions, 5 named struct/union/enum references, and 2 enum entries or anonymous-enum constants detected from the file.

## Control flow
clients issue SSAM_CDEV_REQUEST to submit SAM requests and register notifiers/events via notifier and event descriptor ioctls; reads from the device return ssam_cdev_event payloads. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/ioctl.h>, <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/ioctl.h and linux/types.h and interfaces with the Surface Aggregator cdev driver. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
request payload pointers and lengths cross the user/kernel boundary; target/category/command/instance IDs are firmware contracts and malformed event masks can subscribe to the wrong notification stream. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/surface_aggregator/cdev.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
