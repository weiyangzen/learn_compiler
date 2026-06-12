# Research: sources/linux/fs/ubifs/debug.c

## Purpose

`debug.c` implements UBIFS diagnostics, consistency checkers, debugfs controls, assertion handling, and recovery fault injection. It is the runtime support behind the declarations and macros in `debug.h`, providing dumps of UBIFS metadata, checks for TNC/index/filesystem invariants, emulated power cuts for recovery testing, and per-filesystem/global debugfs knobs.

## Important APIs/Data Structures

- Global state:
  - `static DEFINE_SPINLOCK(dbg_lock)`: serializes diagnostic output.
  - `static struct dentry *dfs_rootdir`: UBIFS debugfs root.
  - `struct ubifs_global_debug_info ubifs_dbg`: global debug flags.
- Dump APIs:
  - `dbg_ntype()`, `dbg_cstate()`, `dbg_jhead()`, `dbg_snprintf_key()`.
  - `ubifs_dump_inode()`, `ubifs_dump_node()`, `ubifs_dump_budg()`, `ubifs_dump_lprops()`, `ubifs_dump_lpt_info()`, `ubifs_dump_leb()`, `ubifs_dump_tnc()`, `ubifs_dump_index()`.
- Checker APIs:
  - `dbg_save_space_info()`, `dbg_check_space_info()`, `dbg_check_synced_i_size()`, `dbg_check_dir()`, `dbg_check_tnc()`, `dbg_walk_index()`, `dbg_check_idx_size()`, `dbg_check_filesystem()`, `dbg_check_data_nodes_order()`, `dbg_check_nondata_nodes_order()`.
- Fault-injection wrappers:
  - `dbg_leb_write()`, `dbg_leb_change()`, `dbg_leb_unmap()`, `dbg_leb_map()`.
- Debugfs lifecycle:
  - `dbg_debugfs_init()`, `dbg_debugfs_exit()`, `dbg_debugfs_init_fs()`, `dbg_debugfs_exit_fs()`.
- Initialization:
  - `ubifs_debugging_init()`, `ubifs_debugging_exit()`, `ubifs_assert_failed()`.
- Internal fsck state:
  - `struct fsck_inode` and `struct fsck_data`, used to build an RB-tree of inode facts while walking the index.

## Control Flow

Dump helpers format UBIFS keys, nodes, znodes, LEB properties, budgeting state, and index contents. `ubifs_dump_node()` validates node magic/type/length before printing type-specific fields and hex data where useful.

Space checking starts with `dbg_save_space_info()`, which snapshots lprops and budgeting data, then later `dbg_check_space_info()` recomputes free space and dumps old/current state on mismatch. Inode and directory checkers recompute synchronized file sizes, directory sizes, and link counts from TNC entries.

Index checking is organized around `dbg_walk_index()`. It ensures the root znode is loaded, walks the index in postorder, and calls optional leaf and znode callbacks. `dbg_check_tnc()` uses `dbg_check_znode()` to validate parent/child links, dirty ancestry, zbranch key ordering, collision ordering, and zbranch address/length consistency. `dbg_check_idx_size()` walks znodes and sums aligned index node sizes.

Filesystem checking uses `dbg_walk_index()` with `check_leaf()`. It reads every leaf node, validates node presence/CRC through TNC read helpers, records inode facts in an RB-tree, counts dent/xent references, computes directory and xattr sizes, and finally `check_inodes()` compares calculated facts against inode metadata.

Recovery testing routes LEB writes/changes/unmaps/maps through `power_cut_emulated()`. That helper probabilistically chooses when and where to fail, can corrupt write buffers, sets `pc_happened`, and makes subsequent debug LEB operations return `-EROFS`.

Debugfs operations route per-filesystem files through `dfs_file_read()`/`dfs_file_write()` and global files through `dfs_global_file_read()`/`dfs_global_file_write()`. Boolean knobs parse `0` or `1`; dump files trigger lprops, budgeting, or TNC dumps.

## Dependencies

- Depends on kernel debug infrastructure: `debugfs`, `pr_err`, `dump_stack`, `print_hex_dump`, `copy_from_user`, and random helpers.
- Depends heavily on UBIFS TNC, LPT, journal, scan, lprops, budgeting, key, and UBI wrappers exposed through `ubifs.h`.
- Uses VFS inode cache lookups (`ilookup()`, `iput()`) while checking filesystem facts.
- Uses Linux RB-tree/list helpers for in-memory fsck state.
- Uses debug flags and structures declared in `debug.h`.

## Integration Points

- `debug.h` exposes the checker/dump/fault-injection APIs and inline flag predicates consumed throughout UBIFS.
- `file.c` and `dir.c` call debug checkers such as `dbg_check_synced_i_size()` and rely on `ubifs_assert()`.
- Low-level I/O paths can be compiled/configured to use `dbg_leb_*()` wrappers during recovery testing.
- Mount/unmount flows allocate `c->dbg`, create per-FS debugfs directories, and remove them before teardown.
- Global debugfs flags combine with per-FS flags through `dbg_is_chk_*()` in `debug.h`.

## Risks

- Many debug checkers are intentionally heavy and may read the full index or many leaf nodes. Enabling them on large filesystems can be expensive.
- Checkers rely on TNC and lprops locks being held or not held as documented by callers. Wrong call context can deadlock or produce inconsistent diagnostics.
- Fault injection corrupts buffers and forces `-EROFS`; it must only run when recovery testing is intentionally enabled.
- Some calculations compensate for lazy lprops state, for example temporarily ignoring `freeable_cnt`; changing this logic risks false positives.
- Debugfs write handlers accept only simple boolean input for knobs and do not provide transactional coordination with ongoing filesystem operations.

## Test/Build Signals

- Build requires debugfs support for debugfs interfaces and relevant UBIFS debug configuration for these paths to matter.
- Useful runtime checks include toggling `chk_general`, `chk_index`, `chk_fs`, and `tst_recovery` through global and per-FS debugfs files.
- Filesystem stress tests with create/link/unlink/rename/truncate should pass with `dbg_check_tnc()` and `dbg_check_filesystem()` enabled.
- Recovery tests should exercise `dbg_leb_write()`, `dbg_leb_change()`, `dbg_leb_unmap()`, and `dbg_leb_map()` under `tst_recovery`.
