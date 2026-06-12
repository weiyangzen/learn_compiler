# Research: sources/linux/fs/jfs/jfs_dtree.h

## Purpose

`jfs_dtree.h` defines the on-disk and in-memory layout contracts for JFS directory B+ trees. It also declares the public directory-tree operations implemented by `jfs_dtree.c`.

## Important APIs/data structures

- `ddata_t` carries either leaf insertion data (`tid`, inode pointer, inode number) or an internal child `pxd_t`.
- `struct dtslot` is the 32-byte directory slot fragment used to chain long names.
- `struct idtentry` is an internal-page router entry containing a child extent descriptor plus key name data.
- `struct ldtentry` is a leaf entry containing inode number, name data, and, for indexed directories, a persistent directory-table index.
- `struct dir_table_slot` stores persistent readdir cookie state: valid/free flag, slot number, page address, or next-free/deleted chain pointer.
- `dtroot_t` describes the inline directory root embedded in the inode, including DASD info, `".."` inode, free slot state, and the sorted table.
- `dtpage_t` describes external directory pages with sibling pointers, slot metadata, sorted-table location, and self extent descriptor.
- Public functions: `dtInitRoot`, `dtSearch`, `dtInsert`, `dtDelete`, `dtModify`, `jfs_readdir`, `check_dtroot`, and `check_dtpage`.

## Control flow

The header encodes how directory operations interpret storage. Root pages use `dtroot_t`; non-root pages use `dtpage_t`; both expose sorted-entry tables through `DT_GETSTBL`. Entry size macros (`NDTINTERNAL`, `NDTLEAF`, `NDTLEAF_LEGACY`) determine whether operations insert directly, extend, or split pages. `DO_INDEX` chooses between legacy offset readdir behavior and persistent index-table behavior.

## Dependencies

This header depends on `jfs_btree.h` for generic B+ tree flags and types, and on broader JFS types such as `pxd_t`, `tid_t`, `struct inode`, and `struct component_name` supplied through included or surrounding kernel/JFS headers.

## Integration points

- `jfs_incore.h` embeds `dtroot_t` and `struct dir_table_slot` in `struct jfs_inode_info`.
- `jfs_dtree.c` implements the declarations and relies on all slot-size and table-size constants.
- `jfs_imap.c` copies directory-root and directory-table state to and from on-disk dinodes.
- VFS directory iteration consumes `jfs_readdir`.

## Risks

- Layout structures are on-disk format contracts; padding, size, endian, or field-order changes would corrupt compatibility.
- The leaf entry has a legacy variant without the `index` field, so callers must choose `NDTLEAF` vs. `NDTLEAF_LEGACY` consistently.
- `DTSaddress`/`addressDTS` split and rebuild 40-bit-ish page addresses across `addr1` and `addr2`; mistakes affect readdir resume after mutation.
- `DIREND` and persistent index values must remain compatible with VFS/NFS cookie expectations.

## Test/build signals

- Build signal: consumers should compile without structure redefinition or prototype drift.
- Runtime signal: directories should survive mount/unmount and readdir across legacy and indexed formats.
- Compatibility signal: existing JFS images with OS/2-style directories must still be readable.
