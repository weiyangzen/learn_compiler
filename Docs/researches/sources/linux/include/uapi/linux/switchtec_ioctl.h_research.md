# Research: sources/linux/include/uapi/linux/switchtec_ioctl.h

## Purpose
`switchtec_ioctl.h` defines the Microchip/Microsemi Switchtec PCIe switch management ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `switchtec_ioctl_flash_info, switchtec_ioctl_flash_part_info, switchtec_ioctl_event_summary_legacy, switchtec_ioctl_event_summary, switchtec_ioctl_event_ctl, switchtec_ioctl_pff_port`; ioctl or command macros `_UAPI_LINUX_SWITCHTEC_IOCTL_H, SWITCHTEC_IOCTL_PART_CFG0, SWITCHTEC_IOCTL_PART_CFG1, SWITCHTEC_IOCTL_PART_IMG0, SWITCHTEC_IOCTL_PART_IMG1, SWITCHTEC_IOCTL_PART_NVLOG, SWITCHTEC_IOCTL_PART_VENDOR0, SWITCHTEC_IOCTL_PART_VENDOR1, SWITCHTEC_IOCTL_PART_VENDOR2, SWITCHTEC_IOCTL_PART_VENDOR3, and 66 more`; and notable constants/attributes `SWITCHTEC_IOCTL_PART_CFG0, SWITCHTEC_IOCTL_PART_CFG1, SWITCHTEC_IOCTL_PART_IMG0, SWITCHTEC_IOCTL_PART_IMG1, SWITCHTEC_IOCTL_PART_NVLOG, SWITCHTEC_IOCTL_PART_VENDOR0, SWITCHTEC_IOCTL_PART_VENDOR1, SWITCHTEC_IOCTL_PART_VENDOR2, SWITCHTEC_IOCTL_PART_VENDOR3, SWITCHTEC_IOCTL_PART_VENDOR4, SWITCHTEC_IOCTL_PART_VENDOR5, SWITCHTEC_IOCTL_PART_VENDOR6, SWITCHTEC_IOCTL_PART_VENDOR7, SWITCHTEC_IOCTL_PART_BL2_0, and 63 more`.
The header exposes 78 preprocessor definitions, 6 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
management tools query flash partitions, event summaries/control, PFF ports, and firmware status through SWITCHTEC_IOCTL_* commands with dedicated structs and partition IDs. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
uses linux/types.h and targets the Switchtec character-device driver exposed for PCIe switch administration. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
flash and event-control operations can affect firmware state; structs include reserved fields and legacy summary layout that must remain compatible. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/switchtec_ioctl.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
