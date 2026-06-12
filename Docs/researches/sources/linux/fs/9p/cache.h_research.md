# Research: sources/linux/fs/9p/cache.h

## Purpose
Declares 9P cache helpers and provides disabled-cache stubs.

## Important APIs/data structures
With `CONFIG_9P_FSCACHE`, declares `v9fs_cache_session_get_cookie` and `v9fs_cache_inode_get_cookie`; otherwise `v9fs_cache_inode_get_cookie` is an inline no-op.

## Control flow
Compile-time conditionals hide FS-Cache details from common 9P code when the feature is off.

## Dependencies
Depends on FS-Cache headers only in enabled builds and on inode/session types from 9P code.

## Integration points
Included by VFS inode, file, address-space, and session code that conditionally uses cache cookies.

## Risks
Disabled builds must not reference missing FS-Cache symbols. The session helper has no no-op declaration here, so callers must be gated by config or feature-specific code.

## Test/build signals
Build signals are clean compilation with `CONFIG_9P_FSCACHE=y/m/n` combinations.
