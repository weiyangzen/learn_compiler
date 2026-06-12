# Research: sources/linux/drivers/s390/cio/cio_debugfs.c

## Purpose
Creates the common CIO debugfs directory under the s390 architecture debugfs tree. It is a small support file used by optional CIO debug/control interfaces such as CRW injection.

## Important APIs/Data Structures
Defines `struct dentry *cio_debugfs_dir`. The only function is `cio_debugfs_init()`, which calls `debugfs_create_dir("cio", arch_debugfs_dir)`.

## Control Flow
At `subsys_initcall` time, the file creates `/sys/kernel/debug/s390/cio` and stores the dentry globally. It does not remove the directory because the code is built-in style initialization.

## Dependencies
Depends on Linux debugfs, the s390 `arch_debugfs_dir`, and the declaration in `cio_debug.h`.

## Integration Points
`cio_inject.c` creates `enable_inject` and `crw_inject` files under `cio_debugfs_dir`. Other CIO debug features can share the directory instead of creating separate top-level entries.

## Risks
There is no explicit error handling for failed directory creation; downstream debugfs file creation may receive a NULL parent and fall back to debugfs behavior. Init ordering matters for consumers that create files at later initcall levels.

## Test/Build Signals
Build with `CONFIG_DEBUG_FS` support. Runtime signals are presence of `/sys/kernel/debug/s390/cio` and successful creation of child files by injection code.
