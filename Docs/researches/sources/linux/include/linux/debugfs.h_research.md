# Research: sources/linux/include/linux/debugfs.h

## Purpose
`debugfs.h` declares the debugfs API for creating non-ABI debugging files, directories, symlinks, automounts, typed value files, register dumps, blobs, arrays, and cancellation-aware file operations.

## Important APIs/data structures
Data wrappers include `struct debugfs_blob_wrapper`, `struct debugfs_reg32`, `struct debugfs_regset32`, `struct debugfs_u32_array`, `struct debugfs_short_fops`, and `struct debugfs_cancellation`. The `DEFINE_DEBUGFS_ATTRIBUTE*` macros build `file_operations` for simple numeric attributes.

When `CONFIG_DEBUG_FS` is enabled, APIs include lookup, create-file variants, unsafe create, create-size, directories, symlinks, automounts, removal, aux-data access, file get/put, attribute read/write helpers, typed scalar creators, blob/regset/array creators, devm seqfile creation, initialization test, bool/string file helpers, and cancellation enter/leave calls. Disabled builds return `ERR_PTR(-ENODEV)`, `-ENODEV`, false, or no-op stubs.

## Control flow
Drivers create a debugfs directory or file tree, optionally attach private data and operations, and remove the root dentry at teardown. Simple attribute macros route open/read/write/release through debugfs/simple-attr helpers. Cancellation objects let long-running file operations register callbacks tied to an open debugfs file.

## Dependencies
The header depends on VFS file/inode/dentry types, `seq_file`, device objects, atomic types, err pointers, runtime PM through optional register-set device pointers, and C11 `_Generic` for selecting full versus short file operation creation.

## Integration points
It integrates driver diagnostics with debugfs, device-managed lifetime via `debugfs_create_devm_seqfile()`, register inspection through `debugfs_regset32`, and printk/indexing indirectly through file operation behavior. It intentionally avoids stable sysfs/procfs ABI promises.

## Risks
Callers are expected to tolerate debugfs creation failure. Passing wrong fops type to the `_Generic` macro can fail compilation. Data lifetime is caller-managed unless a devm helper is used; removing files while callbacks run requires file get/put or cancellation handling.

## Test/build signals
Build signals include both `CONFIG_DEBUG_FS=y` and disabled builds, where callers must still compile. Runtime signals include creating/removing debugfs trees, reading/writing typed entries, register dumps, aux-data retrieval, and cancellation callbacks during teardown.
