# Research: sources/linux/include/uapi/linux/swab.h

## Purpose
`swab.h` defines the byte-swap and halfword-swap macros available to UAPI consumers. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `none declared in this header`; ioctl or command macros `none declared in this header`; and notable constants/attributes `___constant_swab16, ___constant_swab32, ___constant_swab64, ___constant_swahw32, ___constant_swahb32, __swab16, __swab32, __swab64, __swahw32, __swahb32`.
The header exposes 11 preprocessor definitions, 0 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
compile-time constants use ___constant_swab* expressions; runtime __swab* wrappers choose compiler builtins or asm overrides and expose 16/32/64-bit byte and halfword swaps. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/stddef.h>, <asm/bitsperlong.h>, <asm/swab.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h, linux/stddef.h, asm/bitsperlong.h, and asm/swab.h for architecture overrides. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
macros evaluate arguments in expression contexts and depend on type width; ABI consumers must avoid passing side-effecting expressions where an architecture macro might evaluate unexpectedly. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/swab.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
