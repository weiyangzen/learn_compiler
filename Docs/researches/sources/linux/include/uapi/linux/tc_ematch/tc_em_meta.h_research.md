# Research: sources/linux/include/uapi/linux/tc_ematch/tc_em_meta.h

## Purpose
`tc_em_meta.h` defines the metadata extended match ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
tcf_meta_hdr and tcf_meta_val describe left/right metadata operands, value kinds, shifts, masks, and meta IDs/types for comparing packet or system metadata
The header exposes 8 preprocessor definitions, 2 named struct/union/enum references, and 57 enum entries or anonymous-enum constants detected from the file.

## Control flow
tc classifiers evaluate the ematch expression tree and use this header-specific payload to match packet bytes or metadata before choosing a class/action. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/pkt_cls.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h and linux/pkt_cls.h and is consumed by tc ematch netlink parsers plus iproute2 filter syntax. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
match payloads are raw netlink data; callers must maintain alignment, length bounds, and layer-relative offsets to avoid rejected filters or unintended matches. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tc_ematch/tc_em_meta.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
