# Research: sources/linux/include/uapi/linux/msdos_fs.h

## Purpose
This header defines FAT/MS-DOS filesystem boot-sector, directory-entry, ioctl, timestamp, cluster, and magic constants for kernel and user tools. The leading source comment describes: The MS-DOS filesystem constants/structures.

## Important APIs/Data Structures
Exported structs include `__fat_dirent`, `fat_boot_sector`, `fat_boot_fsinfo`, `msdos_dir_entry`, `msdos_dir_slot`. Ioctl-style macros include `VFAT_IOCTL_READDIR_BOTH` = `_IOR('r', 1, struct __fat_dirent[2])`, `VFAT_IOCTL_READDIR_SHORT` = `_IOR('r', 2, struct __fat_dirent[2])`, `FAT_IOCTL_GET_ATTRIBUTES` = `_IOR('r', 0x10, __u32)`, `FAT_IOCTL_SET_ATTRIBUTES` = `_IOW('r', 0x11, __u32)`, `FAT_IOCTL_GET_VOLUME_ID` = `_IOR('r', 0x13, __u32)`. The header exports 50 object-like macros and 6 function-like helper macros; dominant macro families are `FAT_ENT` (3), `FAT_IOCTL` (3), `CASE_LOWER` (2), `FAT_FSINFO` (2), `FAT_MAX` (2), `MSDOS_DPB` (2), `MSDOS_DPS` (2), `VFAT_IOCTL` (2). Representative macros: `SECTOR_SIZE` = `512`, `SECTOR_BITS` = `9`, `MSDOS_DPB` = `(MSDOS_DPS)`, `MSDOS_DPB_BITS` = `4`, `MSDOS_DPS` = `(SECTOR_SIZE / sizeof(struct msdos_dir_entry))`, `MSDOS_DPS_BITS` = `4`, `MSDOS_LONGNAME` = `256`, `CF_LE_W(v)` = `le16_to_cpu(v)`, `CF_LE_L(v)` = `le32_to_cpu(v)`, `CT_LE_W(v)` = `cpu_to_le16(v)`, plus 2 more.

## Control Flow
There is no runtime control flow in this header. The effective flow is ABI selection at compile/preprocess time: include guards prevent duplicate definitions, macros expand to numeric flags or helper expressions, and user/kernel callers populate the exported structures before syscalls, ioctls, socket options, or netlink messages consume them.

## Dependencies
It includes `<linux/types.h>`, `<linux/magic.h>`, `<asm/byteorder.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include filesystem utilities, ioctl callers, boot-sector parsers, and kernel filesystem code that must agree on on-disk or ioctl layouts. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
On-disk structures and ioctl layouts must remain byte-stable; host endianness, packed timestamps, and legacy magic values are common parser hazards. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include filesystem utility builds, ioctl tests, and image/parser tests that verify structure sizes and legacy magic values. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/msdos_fs.h_research.md`; no checklist state is modified.
