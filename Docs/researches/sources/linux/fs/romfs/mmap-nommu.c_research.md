# Research: sources/linux/fs/romfs/mmap-nommu.c

## Purpose
This file provides NOMMU direct mmap support for ROMFS files stored on MTD devices. It allows shared read-only mappings to be backed by the underlying MTD device when the device can supply an unmapped area.

## Important APIs and Data Structures
- `romfs_get_unmapped_area()` validates file and MTD bounds, adjusts offsets by `ROMFS_I(inode)->i_dataoffset`, and delegates to `mtd_get_unmapped_area()`.
- `romfs_mmap_prepare()` permits only NOMMU shared mappings.
- `romfs_mmap_capabilities()` returns MTD mapping capabilities or `NOMMU_MAP_COPY` without MTD.
- `romfs_ro_fops` supplies read-only file operations plus NOMMU mmap hooks.

## Control Flow
When user space requests a mapping, `romfs_mmap_prepare()` rejects non-shared NOMMU mappings with `-ENOSYS`. `get_unmapped_area` then confirms the superblock has `s_mtd`, checks the requested page range stays within inode EOF, rejects nonzero fixed addresses, validates against MTD size, adds the ROMFS file data offset, clamps length to MTD bounds if needed, and asks the MTD layer for an address. `-EOPNOTSUPP` from MTD is translated to `-ENOSYS`.

## Dependencies
The file depends on NOMMU VM interfaces, MTD superblock support, `mtd_get_unmapped_area()`, `mtd_mmap_capabilities()`, and ROMFS inode private data from `internal.h`. It is only compiled when `CONFIG_MMU` is not `y` and `CONFIG_ROMFS_ON_MTD` is enabled.

## Integration Points
`internal.h` declares `romfs_ro_fops` for this build mode, and the Makefile links this object only for NOMMU MTD ROMFS. Superblock/inode code uses `romfs_ro_fops` as the file operations for regular files, making these callbacks visible to VFS mmap handling.

## Risks
Bounds checking must account for both file size and MTD device size; mistakes could map outside the ROMFS image or device. The function requires `addr == 0`, so callers expecting fixed mappings fail. Direct mappings depend on hardware addressability, so support may vary by MTD device even when compiled in.

## Test and Build Signals
Build signals are NOMMU plus `ROMFS_ON_MTD`. Runtime tests should mount an MTD-backed ROMFS image, attempt shared read-only mmap of full and partial files, verify private/non-shared mappings return fallback errors, test EOF and device-boundary failures, and confirm devices without direct mapping report `-ENOSYS` behavior.
