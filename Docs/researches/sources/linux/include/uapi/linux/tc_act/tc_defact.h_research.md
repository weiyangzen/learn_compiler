# Research: sources/linux/include/uapi/linux/tc_act/tc_defact.h

## Purpose
`tc_defact.h` defines the simple defined traffic-control action ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
tc_defact and TCA_DEF_* attributes carry action parameters and arbitrary action data
The header exposes 2 preprocessor definitions, 1 named struct/union/enum references, and 6 enum entries or anonymous-enum constants detected from the file.

## Control flow
classifier hit triggers a generic action controlled by tc_gen action fields. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/pkt_cls.h>. These are the only dependencies visible in the listed source file.

## Integration points
tc action core and linux/pkt_cls.h. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
netlink attributes are extensible and parsed by numeric IDs; userspace must send valid lengths, respect *_MAX bounds, and account for kernel/hardware offload support differences. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tc_act/tc_defact.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
