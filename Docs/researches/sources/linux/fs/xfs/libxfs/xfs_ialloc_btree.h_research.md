# Research: sources/linux/fs/xfs/libxfs/xfs_ialloc_btree.h

## Purpose

`xfs_ialloc_btree.h` declares the inode allocation btree interface and block layout helpers for inobt and finobt. It is the contract between inode allocation logic, generic btree code, repair/staging code, and reservation accounting.

## Important APIs/Data Structures

- Layout macros: `XFS_INOBT_BLOCK_LEN`, `XFS_INOBT_REC_ADDR`, `XFS_INOBT_KEY_ADDR`, and `XFS_INOBT_PTR_ADDR` compute record, key, and pointer addresses within short-form inode btree blocks, accounting for CRC-enabled header size.
- Cursor constructors: `xfs_inobt_init_cursor` and `xfs_finobt_init_cursor`.
- Sizing APIs: `xfs_inobt_maxrecs`, `xfs_iallocbt_maxlevels_ondisk`, and `xfs_iallocbt_calc_size`.
- Sparse conversion: `xfs_inobt_irec_to_allocmask` converts `ir_holemask` into a physical inode allocation bitmap.
- Debug verification: `xfs_inobt_rec_check_count` is real in debug/warn builds and compiles to zero otherwise.
- Reservation/staging: `xfs_finobt_calc_reserves` estimates finobt reserve use; `xfs_inobt_commit_staged_btree` installs a staged btree root into AGI fields.
- Cache lifecycle: `xfs_inobt_init_cur_cache` and `xfs_inobt_destroy_cur_cache`.

## Control Flow

Callers read or hold an AGI buffer, construct an inobt or finobt cursor, and then use generic btree operations. Layout macros are used by btree accessors to index records/keys/pointers inside a block. Repair code can build a staged tree and then call the staged commit helper to replace AGI roots. Mount/module setup initializes the cursor cache before cursor allocation and destroys it at teardown.

## Dependencies

The header forward-declares buffer, cursor, mount, and perag types. It depends on inobt record/key/pointer types and btree header constants from `xfs_format.h`, feature detection through mount state, and transaction types for reservation/staging declarations.

## Integration Points

- `xfs_ialloc_btree.c` implements the declared functions and layout semantics.
- `xfs_ialloc.c` uses cursor constructors, sparse allocmask conversion, and debug record count checks.
- Repair/staging code uses the staged commit declaration to publish rebuilt inobt/finobt roots.
- Per-AG reservation setup calls `xfs_finobt_calc_reserves` to reserve metadata space.

## Risks

- Address macros assume one-based btree indexes; off-by-one callers will read or write the wrong record.
- Header length changes depend on CRC feature state; using the wrong mount or block length corrupts btree traversal.
- The comment notes some macros are used in userspace even if they look unused in the kernel; removing them can break libxfs/xfsprogs.
- `xfs_inobt_rec_check_count` disappearing in non-debug builds means production callers cannot rely on it for mandatory validation.

## Test/Build Signals

- Build signals include both kernel and userspace libxfs consumers of the layout macros.
- Runtime signals include correct cursor construction, inobt/finobt traversal, sparse record handling, and repair staged-root commit.
- Tests should include CRC and non-CRC btree block layouts, leaf and internal node address calculations, sparse inode record validation in debug builds, and cursor cache init/destroy.
