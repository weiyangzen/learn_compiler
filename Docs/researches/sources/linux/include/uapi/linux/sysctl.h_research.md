# Research: sources/linux/include/uapi/linux/sysctl.h

## Purpose
`sysctl.h` defines the legacy binary sysctl syscall numbering and argument struct. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `__sysctl_args`; ioctl or command macros `none declared in this header`; and notable constants/attributes `CTL_MAXNAME`.
The header exposes 2 preprocessor definitions, 1 named struct/union/enum references, and 621 enum entries or anonymous-enum constants detected from the file.

## Control flow
old userspace passes __sysctl_args with a name vector, old/new value buffers, and lengths to the deprecated _sysctl syscall using CTL_* enum values. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/const.h>, <linux/types.h>, <linux/compiler.h>. These are the only dependencies visible in the listed source file.

## Integration points
includes linux/const.h, linux/types.h, and linux/compiler.h; retained for ABI compatibility even though procfs/sysfs/netlink replaced most uses. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
deprecated interface has many historical numeric namespaces; new code should avoid it, and compat pointer/length handling is fragile. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/sysctl.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
