# Research: sources/linux/fs/coda/coda_int.h

## Purpose
This internal header declares Coda module-global symbols and internal lifecycle helpers shared across Coda implementation files.

## Important APIs/Data Structures
- `coda_fs_type` is the filesystem type registered by Coda inode/super code.
- `coda_timeout`, `coda_hard`, and `coda_fake_statfs` are global tunables/state.
- `coda_init_inodecache()` and `coda_destroy_inodecache()` manage inode slab/cache lifecycle.
- `coda_fsync()` is shared between regular file and directory operation tables.
- `coda_sysctl_init()` and `coda_sysctl_clean()` are real functions under `CONFIG_SYSCTL` and no-op inlines otherwise.

## Control Flow
Module initialization can initialize inode caches and sysctl support, while module exit cleans them. Files that need fsync or global tunables include this header rather than exposing those internals through public Coda headers.

## Dependencies
The header forward-declares `struct dentry` and `struct file`, and relies on surrounding kernel headers for `loff_t` and init annotations. Optional sysctl behavior depends on `CONFIG_SYSCTL`.

## Integration Points
`dir.c` uses `coda_fsync()` in directory file operations. `coda_linux.c` defines `coda_fake_statfs`. Inode/super implementation files outside this subset provide the filesystem type and inode cache lifecycle.

## Risks
The no-op sysctl inline functions must match the real function signatures. Globals declared here must have exactly one definition. Since this is an internal header, exposing too much through it can increase coupling among Coda files.

## Test/Build Signals
Build coverage should include `CONFIG_SYSCTL=y` and `n`, module and built-in Coda builds, and successful linkage of global variables and lifecycle functions.
