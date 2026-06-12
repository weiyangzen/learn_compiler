# Research: sources/linux/fs/fat/inode.c

## Purpose
`inode.c` implements FAT superblock mounting, inode allocation/fill/writeback/eviction, address-space operations, mount option parsing, root inode setup, and filesystem initialization.

## Important APIs/Data Structures
- `struct fat_bios_param_block` is a deserialized BIOS parameter block.
- `fat_aops` maps file IO to FAT block mapping through `fat_get_block()`.
- `fat_sops` provides superblock operations.
- `fat_param_spec`, `msdos_param_spec`, and `vfat_param_spec` define mount parameters.
- `fat_fill_super()` validates on-disk geometry and constructs FAT-private state.
- `fat_fill_inode()`, `fat_build_inode()`, `fat_attach()`, and `fat_detach()` manage VFS inodes and FAT directory-position hashes.
- `fat_parse_param()`, `fat_init_fs_context()`, and `fat_free_fc()` manage mount context state.

## Control Flow
The IO path maps blocks by calling `fat_bmap()` and allocates clusters on write when `mmu_private` reaches the requested block. Failed writes truncate any speculative growth. Direct IO falls back to buffered writes if it would extend allocation state.

The mount path allocates `msdos_sb_info`, applies front-end setup, reads and validates the BPB, determines FAT type and geometry, loads NLS tables, initializes inode and directory hashes, creates internal FAT/FSINFO inodes, builds the root inode, sets export operations, and marks the filesystem dirty on writable mounts.

Inode writeback reads the owning directory entry by `i_pos`, rechecks it under the inode hash lock, writes size, attributes, start cluster, and timestamps, then syncs if requested.

## Dependencies
This file depends on all other FAT core files through `fat.h`: cluster mapping/cache, FAT entry allocation, directory operations, file operations, timestamp conversion, error handling, NFS export ops, and sync helpers. It also uses VFS, block device, page cache, fs_context, NLS, RCU, and metadata buffer APIs.

## Integration Points
MS-DOS and VFAT modules call `fat_fill_super()` with their setup functions and use `fat_parse_param()` through their fs_context operations. Directory and namei code call `fat_build_inode()` after finding on-disk entries. NFS export code relies on `fat_iget()` and directory hash attachments. File IO relies on `fat_aops`.

## Risks
Mount validation must handle FAT12/16/32 geometry, FSINFO trust, DOS 1.x fallback, and inconsistent devices. Inode hashes use on-disk directory position, so rename/unlink must attach and detach correctly. Writeback can race with rename and therefore retries if `i_pos` changes. `mmu_private` and `truncate_lock` protect allocation/truncation interactions. Dirty-state handling intentionally avoids clearing pre-existing dirty volumes.

## Test/Build Signals
KUnit timestamp tests cover helpers used by inode serialization. Stronger signals come from mount tests over FAT variants, option parsing, file IO, truncation, statfs, remount read-only/read-write transitions, NFS export mode, and module init/exit creating both cache layers.
