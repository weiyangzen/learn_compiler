# Research: sources/linux/include/uapi/linux/tc_act/tc_pedit.h

## Purpose
`tc_pedit.h` defines the packet edit traffic-control action ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
tc_pedit_key, tc_pedit_sel, pedit_header_type, and pedit_cmd define offset/mask/value edits and extended header-aware commands
The header exposes 6 preprocessor definitions, 4 named struct/union/enum references, and 21 enum entries or anonymous-enum constants detected from the file.

## Control flow
action applies one or more packet writes after classifier match, optionally using extended key metadata. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/pkt_cls.h>. These are the only dependencies visible in the listed source file.

## Integration points
tc filters, checksum action, hardware offload translation. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
netlink attributes are extensible and parsed by numeric IDs; userspace must send valid lengths, respect *_MAX bounds, and account for kernel/hardware offload support differences. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tc_act/tc_pedit.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
