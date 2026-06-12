# Research: sources/linux/include/uapi/linux/stm.h

## Purpose
`stm.h` defines the System Trace Module policy ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `stp_policy_id`; ioctl or command macros `none declared in this header`; and notable constants/attributes `STP_MASTER_MAX, STP_CHANNEL_MAX, STP_POLICY_ID_SET, STP_POLICY_ID_GET, STP_SET_OPTIONS`.
The header exposes 6 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
user space sets/gets STP policy IDs and options using STP_POLICY_ID_* and STP_SET_OPTIONS ioctls with struct stp_policy_id carrying size and ID bytes. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/types.h and integrates with STM/STP character devices that allocate master/channel ranges. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
policy ID buffers use a trailing flexible array; callers must match size to payload and respect STP_MASTER_MAX/STP_CHANNEL_MAX limits. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/stm.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
