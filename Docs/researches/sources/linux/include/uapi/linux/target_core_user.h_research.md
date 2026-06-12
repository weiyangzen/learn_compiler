# Research: sources/linux/include/uapi/linux/target_core_user.h

## Purpose
`target_core_user.h` defines the TCMU userspace SCSI target mailbox and netlink ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tcmu_mailbox, tcmu_opcode, tcmu_cmd_entry_hdr, tcmu_cmd_entry, iovec, tcmu_tmr_entry, tcmu_genl_cmd, tcmu_genl_attr`; ioctl or command macros `none declared in this header`; and notable constants/attributes `TCMU_VERSION, TCMU_MAILBOX_VERSION, TCMU_MAILBOX_FLAG_CAP_OOOC, TCMU_MAILBOX_FLAG_CAP_READ_LEN, TCMU_MAILBOX_FLAG_CAP_TMR, TCMU_MAILBOX_FLAG_CAP_KEEP_BUF, TCMU_UFLAG_UNKNOWN_OP, TCMU_UFLAG_READ_LEN, TCMU_UFLAG_KEEP_BUF, TCMU_OP_MASK, TCMU_SENSE_BUFFERSIZE, TCMU_TMR_UNKNOWN, TCMU_TMR_ABORT_TASK, TCMU_TMR_ABORT_TASK_SET, and 9 more`.
The header exposes 25 preprocessor definitions, 8 named struct/union/enum references, and 23 enum entries or anonymous-enum constants detected from the file.

## Control flow
the kernel posts command, PAD, and task-management entries into a shared mailbox/ring; userspace target daemons process tcmu_cmd_entry/tcmu_tmr_entry data and coordinate through TCMU generic-netlink commands and attributes. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/uio.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h and linux/uio.h and integrates LIO target core with userspace storage backends. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
ring offsets, iovec counts, command status, and mailbox capability flags are ABI-sensitive; daemon/kernel version mismatches must be handled through TCMU_VERSION and mailbox flags. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/target_core_user.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
