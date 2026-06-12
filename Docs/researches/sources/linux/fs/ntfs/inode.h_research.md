# Research: sources/linux/fs/ntfs/inode.h

## Purpose

`inode.h` defines the NTFS driver's in-memory inode model and the public inode-management interface used by the surrounding NTFS code. It extends the VFS inode with `struct ntfs_inode`, records NTFS-specific attribute/runlist state, and exposes helpers for converting between VFS inodes and NTFS inodes.

The file is a contract header rather than an implementation file. Its most important job is to standardize how real inodes, fake attribute inodes, index inodes, and extent inodes represent MFT records, resident/non-resident attributes, sizes, locks, and dirty-state flags.

## Important APIs/Data Structures

- `enum ntfs_inode_mutex_lock_class` names lockdep classes for parent/normal/child inode locks plus extend and EA locking cases.
- `struct ntfs_inode` is the core NTFS inode extension. Key fields include:
  - `size_lock`, `data_size`, `initialized_size`, and `allocated_size` for size coordination.
  - `state` plus `NIno*` helpers for NTFS-specific state bits.
  - `mft_no`, `seq_no`, `mrec`, `mrec_lock`, `folio`, `folio_ofs`, `mft_lcn`, and `mft_lcn_count` for MFT record ownership and mapping.
  - `type`, `name`, and `name_len` to identify the attribute represented by a fake inode or the primary file/directory attribute.
  - `runlist` for non-resident file, index, or attribute mappings.
  - `attr_list`, `attr_list_size`, and attribute-list state bits for split MFT records.
  - `itype.index` for directory/index metadata and `itype.compressed` for compressed or sparse attribute metadata.
  - `extent_lock`, `nr_extents`, and `ext` for base/extent/fake inode relationships.
  - `i_dealloc_clusters` for delayed allocation accounting and `target` for symlink content.
- State bits include dirty flags, resident/non-resident state, attribute-list state, fake inode state, compression/encryption/sparse flags, runlist mapping state, file-name dirty state, deletion/creation state, EA state, and runlist dirty state.
- `NINO_FNS()` and `TAS_NINO_FNS()` generate inline `NInoFoo`, `NInoSetFoo`, `NInoClearFoo`, and test-and-set/clear helpers.
- `struct big_ntfs_inode` embeds `struct ntfs_inode` next to `struct inode` for regular VFS-backed NTFS inodes.
- `NTFS_I()` and `VFS_I()` convert between `struct inode *` and `struct ntfs_inode *` using `container_of`.
- `struct ntfs_attr` carries inode-cache matching data for fake attribute inode lookup.
- Declared APIs cover inode lookup/allocation/free/eviction, mount-time inode loading, setattr/getattr, MFT block mapping, extent attachment, attribute-list creation, inode free-space management, attribute pread/pwrite, initialized-size extension, VFS operation assignment, and locked folio retrieval.

## Control Flow

This header establishes the state transitions used elsewhere:

1. A VFS inode is allocated as `struct big_ntfs_inode`.
2. `ntfs_init_big_inode()` initializes its embedded `struct ntfs_inode` via `__ntfs_init_inode()` and assigns `mft_no` from `vi->i_ino`.
3. Code accesses NTFS state through `NTFS_I(inode)` and returns to VFS state through `VFS_I(ni)`.
4. Attribute-backed fake inodes use `NInoAttr(ni)` and `ext.base_ntfs_ino` to point back to their real/base inode.
5. Non-resident data paths consult `NInoNonResident(ni)` and `ni->runlist`; resident paths use MFT attribute records instead.
6. Dirty state is expressed by bit operations (`NInoSetDirty`, `NInoSetAttrListDirty`, `NInoSetFileNameDirty`, `NInoSetRunlistDirty`) and eventually feeds inode/MFT writeback through declared functions such as `__ntfs_write_inode()` and `ntfs_commit_inode()`.

## Dependencies

- Includes `debug.h`.
- Uses kernel/VFS primitives visible through included NTFS headers elsewhere: `rwlock_t`, `atomic_t`, `mutex`, `timespec64`, `folio`, `inode`, `super_block`, `dentry`, `iattr`, `kstat`, `path`, and `seq_file`.
- Depends on NTFS types declared outside this file, including `struct ntfs_volume`, `struct runlist`, `struct ntfs_attr_search_ctx`, and MFT/attribute constants.

## Integration Points

- `iomap.c` uses `NTFS_I()`, size fields, `mrec_lock`, `runlist`, `i_dealloc_clusters`, and state helpers such as `NInoNonResident()` and `NInoAttr()`.
- `lcnalloc.c` uses `struct ntfs_inode`, `ni->vol`, `ni->mft_no`, and runlist locking/freeing contracts.
- `logfile.c` uses `NTFS_I(log_vi)` to obtain `log_ni`, then reads `initialized_size`, `size_lock`, `runlist`, and volume data.
- Mount, lookup, writeback, truncation, and metadata update code use the declared inode lifecycle and attribute I/O functions.

## Risks

- `struct ntfs_inode` multiplexes several inode roles. Misinterpreting real, fake, and extent inode fields can corrupt base/extent relationships or dereference the wrong union member.
- State bits are independent bit operations; callers must preserve higher-level invariants such as `NI_AttrListNonResident` implying `NI_AttrList`.
- Size fields are copied from on-disk attributes and guarded by `size_lock`; unsynchronized reads can expose stale or inconsistent data.
- `nr_extents` controls the meaning of `ext`; incorrect values can turn an extent array into a base inode pointer or vice versa.
- `ntfs_commit_inode()` ignores the return value of `__ntfs_write_inode()`, so callers that need error handling should use the lower-level function.

## Test/Build Signals

- Header compile coverage should catch missing type declarations, bad inline helper names, and `container_of` misuse.
- Lockdep can validate correct use of the named mutex lock classes.
- Runtime signals include correct mounting, inode lookup of regular files/directories/attribute streams, clean eviction, and successful writeback of dirty MFT records.
- Focused tests should exercise resident files, non-resident files, directories with `$I30`, attributes with attribute lists, extent inodes, sparse/compressed flags, and initialized-size extension.
