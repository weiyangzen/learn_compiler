# Research: sources/linux/fs/nfsd/debugfs.c

## Purpose
This file creates NFSD debugfs controls for server I/O behavior and optional delegated timestamp behavior. The settings affect all NFS versions, exports, and NFSD network namespaces.

## Important APIs/data structures
- `nfsd_debugfs_init` creates `/sys/kernel/debug/nfsd` and control files.
- `nfsd_debugfs_exit` removes the tree.
- Debugfs attributes include `disable-splice-read`, `io_cache_read`, and `io_cache_write`.
- Optional `delegated_timestamps` is created when `CONFIG_NFSD_V4` is enabled.

## Control flow
Each control has get/set callbacks using `DEFINE_DEBUGFS_ATTRIBUTE`. Setting `disable-splice-read` toggles `nfsd_disable_splice_read`; re-enabling splice forces read I/O cache mode to buffered. Setting `io_cache_read` accepts buffered, dontcache, or direct, and selecting dontcache/direct disables splice read. Setting `io_cache_write` accepts buffered, dontcache, or direct values. Init creates files under the top directory; exit removes recursively.

## Dependencies
The file depends on debugfs, NFSD global tuning variables, and optional NFSv4 delegated timestamp state.

## Integration points
NFSD service initialization and teardown call the init/exit functions when debugfs support is built. VFS read/write paths consult the global variables adjusted here.

## Risks
Controls mutate global behavior immediately, so invalid values must be rejected. Interdependencies are enforced only in setters: splice read cannot coexist with non-buffered read cache modes. Write setter accepts `NFSD_IO_DIRECT` despite the comment listing only buffered/dontcache, so downstream write path support must match the enum semantics.

## Test/build signals
Build signal is `CONFIG_DEBUG_FS` with NFSD. Runtime validation should read/write each debugfs file, verify invalid values return `-EINVAL`, confirm splice/read-cache coupling, and ensure recursive cleanup on module unload.
