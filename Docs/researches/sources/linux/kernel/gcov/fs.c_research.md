# Research: sources/linux/kernel/gcov/fs.c

## Purpose
Provides the debugfs frontend for kernel gcov data. It builds a `/sys/kernel/debug/gcov` directory tree from compiler coverage records, exposes synthesized `.gcda` data through seq_file reads, creates helper symlinks for gcov tools, and handles reset/removal events.

## Important APIs/data structures
`struct gcov_node` represents either a directory or coverage file node and tracks child nodes, loaded `gcov_info` pointers, optional persisted unloaded data, debugfs dentries, symlink dentries, and basename. `struct gcov_iterator` owns a serialized gcda buffer for a single open file. Important operations include `gcov_event()`, `gcov_fs_init()`, `gcov_seq_open()`, `gcov_seq_write()`, `reset_write()`, `add_node()`, `add_info()`, and `remove_info()`.

## Control flow
Initialization creates the debugfs root and reset file, then calls `gcov_enable_events()` to replay known coverage records. A `GCOV_ADD` event locates an existing node by filename or constructs directories and a file node. A `GCOV_REMOVE` event either persists a duplicate of counters when `gcov_persist` is enabled or removes the node. Opening a coverage file accumulates loaded and unloaded counters into a duplicate, serializes it with `convert_to_gcda()`, and streams the buffer in page-sized seq_file chunks. Writing a coverage file resets its counters or deletes an unloaded-only node.

## Dependencies
Depends on the generic gcov backend API in `gcov.h`, debugfs, seq_file, module events, `OBJTREE`/`SRCTREE` build definitions, and kernel allocation/string helpers.

## Integration points
Compiler-specific backends call `gcov_event()`. Userspace gcov tooling reads the debugfs hierarchy and follows generated `.gcno` symlinks. The boot parameter `gcov_persist=` controls module unload behavior.

## Risks
Node lifetime is guarded by `node_lock`, but open files deliberately operate on duplicates to reduce concurrent access complexity. Path construction handles `.` and `..`, but failed intermediate allocation triggers parent cleanup. Multiple loaded objects with the same filename require compatibility checks before counts are merged.

## Test/build signals
Signals include `device_initcall(gcov_fs_init)`, successful debugfs hierarchy creation, readable gcda data, reset file behavior, module load/unload events, and correct symlink targets for in-tree and external builds.
