# Research: sources/linux/fs/nilfs2/ifile.h

## Purpose
`ifile.h` declares helpers for mapping raw NILFS inode records inside the inode metadata file and exposes the ifile allocation/lookup API.

## Important APIs/data structures
- `nilfs_ifile_map_inode()` maps a raw `struct nilfs_inode` in a buffer's folio at the persistent allocator entry offset.
- `nilfs_ifile_unmap_inode()` unmaps that local mapping.
- Public functions cover inode create, delete, block lookup, free-inode count, and ifile read.

## Control flow
Callers obtain a buffer head for an inode entry, map the raw inode with the inline helper, read or modify fields, then unmap with `nilfs_ifile_unmap_inode()`. The implementation file manages allocation and metadata dirtying.

## Dependencies
The header includes VFS and buffer-head types plus local `mdt.h` and `alloc.h`, because the inline mapping helper depends on `nilfs_palloc_entry_offset()`.

## Integration points
`inode.c` maps raw inodes for read/write/update and uses create/delete APIs during inode lifecycle. `cpfile.c` stores an ifile inode image in checkpoint entries.

## Risks
The mapping helper assumes the supplied buffer head belongs to the correct ifile entry. Callers must unmap local folio mappings promptly and must keep buffer-head lifetime valid across access.

## Test/build signals
Compile coverage should validate the inline helper against folio mapping APIs. Runtime coverage should include inode read/writeback paths and checkpoint restore of the ifile.
