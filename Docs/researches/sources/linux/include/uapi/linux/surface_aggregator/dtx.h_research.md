# Research: sources/linux/include/uapi/linux/surface_aggregator/dtx.h

## Purpose
`dtx.h` defines the Surface Book detachable-base control ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `sdtx_device_mode, sdtx_event, sdtx_event_code, sdtx_base_info`; ioctl or command macros `SDTX_IOCTL_EVENTS_ENABLE, SDTX_IOCTL_EVENTS_DISABLE, SDTX_IOCTL_LATCH_LOCK, SDTX_IOCTL_LATCH_UNLOCK, SDTX_IOCTL_LATCH_REQUEST, SDTX_IOCTL_LATCH_CONFIRM, SDTX_IOCTL_LATCH_HEARTBEAT, SDTX_IOCTL_LATCH_CANCEL, SDTX_IOCTL_GET_BASE_INFO, SDTX_IOCTL_GET_DEVICE_MODE, and 1 more`; and notable constants/attributes `SDTX_CATEGORY_STATUS, SDTX_CATEGORY_RUNTIME_ERROR, SDTX_CATEGORY_HARDWARE_ERROR, SDTX_CATEGORY_UNKNOWN, SDTX_CATEGORY_MASK, SDTX_CATEGORY, SDTX_STATUS, SDTX_ERR_RT, SDTX_ERR_HW, SDTX_UNKNOWN, SDTX_SUCCESS, SDTX_LATCH_CLOSED, SDTX_LATCH_OPENED, SDTX_BASE_DETACHED, and 23 more`.
The header exposes 38 preprocessor definitions, 4 named struct/union/enum references, and 8 enum entries or anonymous-enum constants detected from the file.

## Control flow
applications enable events, request latch operations, send heartbeat/confirm/cancel operations, and query base info, device mode, or latch status through SDTX_IOCTL_* commands; read events carry sdtx_event codes. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/ioctl.h>, <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/ioctl.h and linux/types.h and sits beside the broader Surface Aggregator cdev ABI. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
detach state is safety-critical hardware control; callers must interpret status/error category bits and maintain heartbeat semantics during latch requests. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/surface_aggregator/dtx.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
