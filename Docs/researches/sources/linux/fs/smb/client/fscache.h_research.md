# Research: sources/linux/fs/smb/client/fscache.h

## Purpose

`fscache.h` declares the CIFS FS-Cache integration interface and provides inline helpers or no-op stubs depending on `CONFIG_CIFS_FSCACHE`. It lets the rest of the CIFS client call fscache-related functions without scattering configuration checks through file and inode code.

## Important APIs/data structures

- `struct cifs_fscache_volume_coherency_data` stores volume coherency fields: resource ID, volume creation time, and volume serial number.
- `struct cifs_fscache_inode_coherency_data` stores inode coherency fields derived from mtime and ctime seconds/nanoseconds.
- `cifs_fscache_get_super_cookie()` and `cifs_fscache_release_super_cookie()` manage tcon-level cache volumes.
- `cifs_fscache_get_inode_cookie()`, `cifs_fscache_unuse_inode_cookie()`, and `cifs_fscache_release_inode_cookie()` manage inode-level cookies.
- `cifs_fscache_fill_coherency()` converts inode timestamps into little-endian coherency data.
- `cifs_inode_cookie()` returns the netfs cookie stored in `CIFS_I(inode)->netfs`.
- `cifs_invalidate_cache()` invalidates an inode cookie with updated coherency data and current file size.
- `cifs_fscache_enabled()` tests whether the inode cookie is enabled.

## Control flow

When FS-Cache is enabled, callers acquire a super cookie for a tree connection, acquire inode cookies under that volume, use/unuse cookies around file opens and closes, invalidate cookies after direct writes or coherency-changing operations, and release cookies during teardown. Inline helpers hide the details of netfs cookie lookup and coherency filling.

When FS-Cache is disabled, all exported operations become no-op stubs, `cifs_inode_cookie()` returns NULL, and `cifs_fscache_enabled()` returns false. This keeps callers simple and lets normal CIFS builds compile without fscache support.

## Dependencies

The header depends on Linux swap and fscache headers plus CIFS global structures. Enabled helpers depend on netfs inode embedding in `struct cifsInodeInfo`, timestamp accessors, endian conversion helpers, and fscache invalidation/cookie APIs.

## Integration points

- `fscache.c` implements the non-inline declarations when FS-Cache is enabled.
- `file.c` uses `cifs_fscache_enabled()` to request read access for write-only opens, `cifs_inode_cookie()` for `fscache_use_cookie()`, `cifs_fscache_unuse_inode_cookie()` on close, and `cifs_invalidate_cache()` after direct writes or fallback access changes.
- Inode setup and teardown code outside this listed subset can call the inode cookie lifecycle functions declared here.
- Cache invalidation integrates with netfs state through `netfs_i_cookie()` and `CIFS_I(inode)->netfs`.

## Risks

- The header currently repeats the same enabled-function prototypes, which is harmless for compilation but creates maintenance noise.
- Disabled stubs must match enabled signatures exactly, or callers will compile differently across kernel configurations.
- Coherency data is timestamp-based for inodes; any caller that fails to update inode timestamps before invalidating may provide stale coherency.
- `cifs_inode_cookie()` assumes the inode is a CIFS inode with initialized netfs state.
- Callers must still ensure fscache volume and inode cookie lifetimes are ordered correctly; the header only provides accessors and wrappers.

## Test/build signals

- Build both `CONFIG_CIFS_FSCACHE=y` and disabled configurations to validate real declarations and stubs.
- Tests should exercise cache invalidation after direct writes, close-time unuse with updates, inode cookie enablement checks, and behavior when fscache is disabled.
- Static review should check that any new fscache function added to `fscache.c` has a matching disabled stub here.
