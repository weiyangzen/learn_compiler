# Research: sources/linux/fs/jfs/jfs_dinode.h

## Purpose
This header defines the on-disk JFS dinode layout and the extended inode mode/attribute bits used by Linux and OS/2-compatible JFS metadata.

## Important APIs/Data Structures
The central structure is `struct dinode`, a 512-byte on-disk inode layout with base POSIX metadata, extent descriptors, ACL and EA descriptors, directory indexing fields, and a union for directory, file, special-file, fast-symlink, inline-EA, and xtree-root storage. Macros alias union members such as `di_dtroot`, `di_xtroot`, `di_rdev`, `di_fastsymlink`, and `di_inlineea`. The file also defines extended flags including `IFJOURNAL`, `ISPARSE`, `INLINEEA`, `IREADONLY`, `IHIDDEN`, `ISYSTEM`, and Linux-visible flags like `JFS_APPEND_FL` and `JFS_IMMUTABLE_FL`.

## Control Flow
There is no executable flow. The layout controls how inode read/write code interprets bytes on disk and how ioctl/fileattr code maps user-visible flags.

## Dependencies
The structure uses JFS-specific descriptor and tree types such as `pxd_t`, `dxd_t`, `dtroot_t`, `xtroot_t`, `struct timestruc_t`, and `struct dir_table_slot`, which must be defined before or alongside consumers.

## Integration Points
Inode load/store code consumes this layout through `diRead` and `diWriteSpecial`. `ioctl.c` uses the `JFS_*_FL` values for generic file attribute translation. Symlink and xattr paths rely on inline storage aliases for fast symlink and inline EA data.

## Risks
This is an on-disk ABI; field size, alignment, endian annotations, and union offsets must not drift. The union overlays directory and file-specific data, so mode interpretation must be correct before reading aliases. Inline symlink data can overflow into inline EA space by design, which consumers must handle carefully.

## Test/Build Signals
Build tests catch missing dependent type definitions. Runtime validation should include reading/writing regular files, directories with index tables, special files, fast symlinks, inline EAs, and file attributes mapped through `mode2`.
