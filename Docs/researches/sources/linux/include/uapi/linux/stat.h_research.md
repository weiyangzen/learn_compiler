# Research: sources/linux/include/uapi/linux/stat.h

## Purpose
`stat.h` defines the file type, permission, and statx result ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `statx_timestamp, statx`; ioctl or command macros `none declared in this header`; and notable constants/attributes `STATX_TYPE, STATX_MODE, STATX_NLINK, STATX_UID, STATX_GID, STATX_ATIME, STATX_MTIME, STATX_CTIME, STATX_INO, STATX_SIZE, STATX_BLOCKS, STATX_BASIC_STATS, STATX_BTIME, STATX_MNT_ID, and 17 more`.
The header exposes 62 preprocessor definitions, 2 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
stat/statx syscalls return masks, attributes, timestamps, inode/device IDs, sizes, block counts, mount IDs, direct-I/O alignment, and atomic-write geometry using struct statx and statx_timestamp. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
included by libc and filesystem tools; linux/types.h supplies __u* and __s* field widths used by statx. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
statx is extensible via masks and spare fields; callers must check stx_mask and not read unsupported fields, while producers must preserve reserved fields as zero. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/stat.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
