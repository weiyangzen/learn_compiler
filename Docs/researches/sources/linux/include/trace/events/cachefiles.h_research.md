# Research: sources/linux/include/trace/events/cachefiles.h

## Purpose
This header defines the `cachefiles` trace system for FS-Cache backing-file operations. It records object references, lookup/create/link/unlink/rename, coherency checks, read/write/truncate activity, VFS and IO errors, object active-state transitions, and on-demand cache daemon messages.

## Important APIs/Data Structures
It defines enums for object reference reasons, object kill reasons, coherency reasons, truncation reasons, prepare-read reasons, and error locations. Symbolic tables are exported with `TRACE_DEFINE_ENUM()`. Events snapshot `struct cachefiles_object`, `struct cachefiles_volume`, `struct cachefiles_msg`, `struct cachefiles_open`, `struct cachefiles_read`, `struct inode`, and netfs source state.

## Control Flow
The header defines enum values once, exports them, then reuses the same tables for `__print_symbolic()`. Events copy debug ids, cookie ids, inode numbers, object ids, message ids, byte ranges, flags, coherency aux data, content states, and error codes. Several events handle a NULL object by recording object id zero.

## Dependencies
It includes `linux/tracepoint.h` and depends on CacheFiles, FS-Cache, and netfs types being visible where used. It also relies on endian helpers for coherency aux data.

## Integration Points
CacheFiles implementation code can expose backing-file lifecycle and on-demand userspace-cache protocol state under `cachefiles:*`, allowing correlation with netfs read sources and cache coherency decisions.

## Risks
The `cachefiles_coherency` comment says the object may be NULL, but the assignment dereferences `obj`; call sites must not pass NULL there. Trace output includes cache inode and object ids that may be sensitive in some diagnostics.

## Test/Build Signals
Signals include enum export without duplicate definitions, generated CacheFiles event formats, symbolic reason output, and runtime traces during lookup, coherency validation, prepared reads, VFS errors, and on-demand open/read/close flows.
