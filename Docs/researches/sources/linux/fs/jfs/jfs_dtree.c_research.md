# Research: sources/linux/fs/jfs/jfs_dtree.c

## Purpose

`jfs_dtree.c` implements the JFS directory B+ tree: lookup, insertion, deletion, rename-time inode replacement, directory root initialization, readdir traversal, and structural validation helpers. It handles both legacy OS/2-style directories and newer directories with persistent directory-entry indexes used as stable readdir cookies.

## Important APIs/data structures

- Public entry points: `dtSearch`, `dtInsert`, `dtDelete`, `dtModify`, `dtInitRoot`, `jfs_readdir`, `check_dtroot`, and `check_dtpage`.
- Directory pages use `dtroot_t` for the inline inode root and `dtpage_t` for external pages. Entries are stored in `struct ldtentry` for leaves and `struct idtentry` for internal router entries.
- Persistent readdir indexing uses `struct dir_table_slot`, `add_index`, `free_index`, `modify_index`, and `read_index`. Inline table entries live in `JFS_IP(ip)->i_dirtable`; larger tables are backed by the directory's xtree.
- B+ tree traversal state is kept in `struct btstack`; transaction logging uses JFS tlocks, `struct dt_lock`, and line-lock vectors.

## Control flow

- `dtSearch` uppercases names for case-insensitive mounts, descends from root through sorted-entry tables, and returns either a lookup result or a pinned insertion/deletion location in `btstack`.
- `dtInsert` consumes a `dtSearch` result, computes required slots, creates a persistent index when enabled, and either inserts directly or calls `dtSplitUp`.
- `dtSplitUp` handles root split, first-page extension, and normal leaf/internal splits. It propagates router entries upward with prefix-compressed keys at the leaf-parent level.
- `dtDelete` finds the leaf entry, frees or chains its directory index cookie, deletes the slot, and updates moved entries' table positions. Empty pages are removed by `dtDeleteUp`, which can propagate deletion upward and relink sibling pages.
- `jfs_readdir` emits `"."`, `".."`, then walks leaf entries. With `DO_INDEX`, it resumes using persistent indexes; without it, it uses legacy page/index offsets. It can repair missing/bad entry indexes by calling `add_missing_indices` in a transaction when writable.
- `dtModify` is the narrow rename helper that replaces the inode number stored in an existing leaf entry.
- `check_dtroot` and `check_dtpage` validate freelists, sorted tables, duplicate slot references, and page bounds.

## Dependencies

This file depends on JFS B+ tree conventions from `jfs_btree.h`, directory structures from `jfs_dtree.h`, inode-private state from `jfs_incore.h`, transaction/logging helpers, metapage I/O, block allocation (`dbAlloc`, `dbFree`, `dbReAlloc`), quota accounting, unicode/name conversion, and xtree helpers used for external directory index tables.

## Integration points

- Called from JFS directory inode operations for lookup/create/unlink/rename/readdir paths.
- Persists directory-root changes through inode commit handling in `jfs_imap.c`, which copies `i_dtroot` and directory table data into the on-disk dinode.
- External persistent index table storage uses the directory xtree and therefore interacts with xtree allocation, truncation, commit flags, and quota accounting.
- `PARENT(ip)` and `i_dtroot.header.idotdot` feed parent lookup and `".."` emission.

## Risks

- Directory slot freelists and sorted-entry tables are compact encodings; stale or duplicate indexes can cause out-of-bounds reads or lost entries if validation is bypassed.
- Persistent directory indexes have migration and repair paths; failures in `add_index` or table-page allocation can degrade readdir cookie stability.
- Split and delete paths pin several metapages and log granular line locks; missed `DT_PUTPAGE`/rollback paths would leak pins or leave inconsistent metadata.
- Case-insensitive routing relies on uppercase router keys and prefix compression; changing comparison or key extraction can break search correctness.
- Several paths intentionally repair or tolerate corrupt on-disk metadata, so tests must cover both normal and damaged-directory cases.

## Test/build signals

- Build signal: this file should compile with JFS enabled and must satisfy exported prototypes in `jfs_dtree.h`.
- Runtime signals: directory create/delete/rename, large directory split/merge, readdir resume cookies, NFS cookie behavior, case-insensitive mount lookups, and fsck/recovery of directory pages.
- Error-path signals: injected allocation/metapage failures during split, deletion, index-table growth, and missing-index repair.
