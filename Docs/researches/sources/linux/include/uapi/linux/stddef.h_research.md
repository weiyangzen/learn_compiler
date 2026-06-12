# Research: sources/linux/include/uapi/linux/stddef.h

## Purpose
`stddef.h` defines the UAPI-safe helpers for C layout annotations and flexible arrays. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `__struct_group_tag`; ioctl or command macros `none declared in this header`; and notable constants/attributes `__always_inline, __struct_group_tag, __struct_group, __DECLARE_FLEX_ARRAY, __counted_by, __counted_by_le, __counted_by_be, __counted_by_ptr, __kernel_nonstring`.
The header exposes 10 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
headers use __struct_group, __DECLARE_FLEX_ARRAY, __counted_by*, and __kernel_nonstring to describe layout and static-analysis annotations without imposing kernel-only definitions on userspace. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/compiler_types.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/compiler_types.h and is included by low-level UAPI headers such as swab.h. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
these macros deliberately preserve C ABI layout; misuse around anonymous structs/unions or flexible arrays can alter offsets visible to userspace. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/stddef.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
