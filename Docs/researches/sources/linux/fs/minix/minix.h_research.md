# Research: sources/linux/fs/minix/minix.h

## Purpose

This header defines the private Minix filesystem interface shared by the Minix source files. It declares in-memory superblock and inode extensions, version constants, helper accessors, bitmap endian operations, and cross-file function prototypes.

## Important APIs and Data Structures

- `struct minix_inode_info` embeds Minix-specific zone pointer storage, metadata buffer-head tracking, and the VFS inode.
- `struct minix_sb_info` stores parsed superblock parameters, bitmap buffer arrays, the superblock buffer, and the Minix version.
- `INODE_VERSION(inode)` reads the Minix version from the inode's superblock private data.
- `minix_sb()` and `minix_i()` recover private filesystem structures from VFS objects.
- `minix_blocks_needed()` computes how many bitmap blocks are needed for a number of bits.
- Bitmap macros select native-endian, big-endian 16-bit indexed, or little-endian bit operations depending on configuration.
- Prototypes expose inode, block, directory, file, truncate, getattr, fsync, and itree operations across Minix translation units.

## Control Flow

The header has no runtime control flow, but it determines compile-time behavior. The endian section first rejects incompatible native-endian and big-endian-16-bit-indexed combinations. It then selects the appropriate implementations for `minix_test_and_set_bit()`, `minix_set_bit()`, `minix_test_and_clear_bit()`, `minix_test_bit()`, and `minix_find_first_zero_bit()`. The selected operations are used by bitmap allocation/free code outside this file and by `inode.c` when reserving bitmap bit zero.

## Dependencies

The header includes `<linux/fs.h>`, `<linux/pagemap.h>`, and `<linux/minix_fs.h>`. It depends on VFS structures such as `struct inode`, `struct super_block`, `struct dentry`, `struct folio`, and `struct file`, plus Minix on-disk format declarations from the public Minix header.

## Integration Points

- `inode.c` uses the private structures, version constants, raw inode prototypes, and version-specific itree prototypes.
- `namei.c` uses directory and inode operation prototypes, `minix_new_inode()`, `minix_set_inode()`, and directory-entry helpers.
- The itree files use `minix_i()`, block allocation prototypes, and version constants.
- Directory implementation files outside the work item provide `minix_find_entry()`, `minix_add_link()`, `minix_delete_entry()`, `minix_make_empty()`, `minix_empty_dir()`, `minix_set_link()`, `minix_dotdot()`, and `minix_inode_by_name()`.

## Risks

- `struct minix_inode_info` reserves 16 entries for both V1 and V2/V3 in-memory zone arrays, while raw inode readers/writers copy fewer entries; mismatched copy counts would corrupt state.
- Bitmap endian selection is configuration-sensitive; a wrong macro choice makes allocation bitmaps incompatible with on-disk format.
- `minix_sb()` assumes `sb->s_fs_info` is initialized and typed correctly, so mount failure paths must clear it carefully.
- Any prototype signature drift from VFS operation types will surface as build errors or subtle callback mismatches.

## Test and Build Signals

- Build matrix coverage should include relevant Minix endian configuration variants when supported by the target architecture.
- Compile signals include successful type checking of all Minix cross-file callbacks against VFS operation tables.
- Runtime signals include correct inode and block allocation/free behavior on little-endian and configured big-endian bitmap formats.
- Static checks should watch for `struct minix_inode_info` layout assumptions because the inode cache allocates this exact type.
