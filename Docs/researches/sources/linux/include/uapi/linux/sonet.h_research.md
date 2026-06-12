# Research: sources/linux/include/uapi/linux/sonet.h

## Purpose
`sonet.h` defines the SONET/SDH physical-layer ATM ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `sonet_stats`; ioctl or command macros `SONET_GETSTAT, SONET_GETSTATZ, SONET_SETDIAG, SONET_CLRDIAG, SONET_GETDIAG, SONET_SETFRAMING, SONET_GETFRAMING, SONET_GETFRSENSE, SONET_INS_SBIP, SONET_INS_LBIP, and 9 more`; and notable constants/attributes `__SONET_ITEMS, __HANDLE_ITEM, SONET_GETSTAT, SONET_GETSTATZ, SONET_SETDIAG, SONET_CLRDIAG, SONET_GETDIAG, SONET_SETFRAMING, SONET_GETFRAMING, SONET_GETFRSENSE, SONET_INS_SBIP, SONET_INS_LBIP, SONET_INS_PBIP, SONET_INS_FRAME, and 7 more`.
The header exposes 22 preprocessor definitions, 1 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
ATM PHY management code accepts SONET_* ioctls to read or zero statistics, set diagnostic injection bits, choose framing, and inspect frame-sense bytes. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: none in this header; it relies on surrounding UAPI include context and literal constants.

## Integration points
used with ATM device ioctls based on ATMIOC_PHYTYP and expects the caller to use the same ioctl numbering contract as the ATM core. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
diagnostic bit masks can intentionally inject line/path errors; struct sonet_stats is macro-generated, so field order is ABI-sensitive. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/sonet.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
