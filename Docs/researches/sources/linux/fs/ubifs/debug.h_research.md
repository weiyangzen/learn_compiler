# Research: sources/linux/fs/ubifs/debug.h

## Purpose

`debug.h` declares UBIFS debugging state, debug message/assert macros, debugfs naming constants, runtime flag predicates, dump/checker APIs, debug LEB I/O wrappers, and debugfs lifecycle hooks. It is the public header through which the rest of UBIFS consumes the implementation in `debug.c` and related debug checkers.

## Important APIs/Data Structures

- Callback typedefs:
  - `dbg_leaf_callback`.
  - `dbg_znode_callback`.
- Debugfs naming:
  - `UBIFS_DFS_DIR_NAME`.
  - `UBIFS_DFS_DIR_LEN`.
- `struct ubifs_debug_info`: per-filesystem debug state, including old-index tracking, power-cut emulation counters, LPT checker fields, saved budgeting/lprops snapshots, boolean checker flags, and per-FS debugfs dentries.
- `struct ubifs_global_debug_info`: global checker/recovery flags that apply across mounts.
- Assertion and logging macros:
  - `ubifs_assert()`.
  - `ubifs_assert_cmt_locked()`.
  - `ubifs_dbg_msg()`, `ubifs_dbg_msg_key()`.
  - Category wrappers such as `dbg_gen()`, `dbg_jnl()`, `dbg_tnc()`, `dbg_find()`, and `dbg_rcvry()`.
- Flag predicates:
  - `dbg_is_chk_gen()`, `dbg_is_chk_index()`, `dbg_is_chk_orph()`, `dbg_is_chk_lprops()`, `dbg_is_chk_fs()`, `dbg_is_tst_rcvry()`, `dbg_is_power_cut()`.
- External API declarations for dump, check, LEB wrapper, debugfs, and init/exit functions.

## Control Flow

Most macros are inline front doors into debug behavior. `ubifs_assert()` checks an expression and calls `ubifs_assert_failed()` with file and line metadata when false. `ubifs_assert_cmt_locked()` verifies the commit semaphore is already write-locked by attempting and undoing a trylock.

Debug message macros format subsystem-specific messages using `pr_debug()`, current PID, and optionally a formatted UBIFS key. The category macros do not test runtime flags themselves; they depend on dynamic debug/log configuration.

The `dbg_is_chk_*()` predicates combine global and per-filesystem booleans. A checker is considered enabled if either `ubifs_dbg.<flag>` or `c->dbg-><flag>` is set. `dbg_is_power_cut()` reports whether a recovery-test power cut already happened for the current filesystem.

## Dependencies

- Requires UBIFS core types such as `struct ubifs_info`, `struct ubifs_zbranch`, `struct ubifs_znode`, `struct ubifs_lp_stats`, and `struct ubifs_budg_info`.
- Depends on kernel synchronization and debug primitives through included UBIFS/kernel headers: semaphores, dentries, current task, and `pr_debug()`.
- Function declarations correspond primarily to implementations in `debug.c`, with some checker implementations residing in related subsystems as noted by `debug.c`.

## Integration Points

- Included by `ubifs.h` or UBIFS source files that need assertions, debug output, and checker declarations.
- `debug.c` defines the global `ubifs_dbg`, initializes `struct ubifs_debug_info`, and implements most declared APIs.
- Files such as `dir.c`, `file.c`, and `find.c` use category logging and checker predicates to gate expensive validation.
- Debugfs mount/unmount code uses `dbg_debugfs_init_fs()` and `dbg_debugfs_exit_fs()` to attach per-FS controls.

## Risks

- The inline predicates assume `c->dbg` is initialized. Calling them before `ubifs_debugging_init()` or after `ubifs_debugging_exit()` would dereference invalid debug state.
- `ubifs_assert_cmt_locked()` performs a trylock side effect; using it on the wrong semaphore state can perturb lock ordering in debug builds.
- Category debug macros always format arguments when compiled in; expensive arguments should not be passed casually.
- `UBIFS_DFS_DIR_LEN` encodes assumptions about UBI/volume number widths; larger identifiers would make `dbg_debugfs_init_fs()` refuse to create the directory.

## Test/Build Signals

- Compile-time coverage should ensure every declaration in `debug.h` matches an implementation or intended external checker.
- Runtime validation includes enabling global and per-FS debugfs flags and confirming `dbg_is_chk_*()` gates expensive checks.
- Assertion policy should be tested for report, read-only, and panic actions where supported by the broader UBIFS configuration.
