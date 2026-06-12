# Research: sources/linux/include/uapi/linux/mount.h

## Purpose
This header defines mount API flags and structures for fsopen/fsconfig/fsmount/move_mount/open_tree/mount_setattr/listmount/statmount operations. The leading source comment describes: These are the fs-independent mount-flags: up to 32 flags are supported Usage of these is restricted within the kernel to core mount(2) code and callers of sys_mount() only. Filesystems should be using the SB_* equivalent instead..

## Important APIs/Data Structures
Exported structs include `mount_attr`, `statmount`, `mnt_id_req`. Named enums include `fsconfig_command`. The header exports 86 object-like macros and 0 function-like helper macros; dominant macro families are `MOUNT_ATTR` (12), `MOVE_MOUNT` (9), `STATMOUNT_MNT` (7), `OPEN_TREE` (3), `MNT_ID` (2), `MS_MGC` (2), `STATMOUNT_FS` (2), `STATMOUNT_OPT` (2). Representative macros: `MS_RDONLY` = `1`, `MS_NOSUID` = `2`, `MS_NODEV` = `4`, `MS_NOEXEC` = `8`, `MS_SYNCHRONOUS` = `16`, `MS_REMOUNT` = `32`, `MS_MANDLOCK` = `64`, `MS_DIRSYNC` = `128`, `MS_NOSYMFOLLOW` = `256`, `MS_NOATIME` = `1024`, plus 2 more.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include filesystem utilities, ioctl callers, boot-sector parsers, and kernel filesystem code that must agree on on-disk or ioctl layouts. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
On-disk structures and ioctl layouts must remain byte-stable; host endianness, packed timestamps, and legacy magic values are common parser hazards. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include filesystem utility builds, ioctl tests, and image/parser tests that verify structure sizes and legacy magic values. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mount.h_research.md`; no checklist state is modified.
