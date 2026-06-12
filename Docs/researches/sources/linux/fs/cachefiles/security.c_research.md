# Research: sources/linux/fs/cachefiles/security.c

## Purpose
`security.c` manages the credentials CacheFiles uses when accessing the backing cache filesystem. It creates a kernel credential, optionally applies a daemon-specified security context, derives create-file labeling from the cache root, and checks that security policy permits directory and file creation.

## Important APIs and Data Structures
Public functions are `cachefiles_get_security_ID()` and `cachefiles_determine_cache_security()`. They populate `cache->cache_cred`, `cache->secid`, and `cache->have_secid` in `struct cachefiles_cache`. The static helper `cachefiles_check_cache_dir()` uses LSM inode hooks to test mkdir/create permission.

## Control Flow
`cachefiles_get_security_ID()` calls `prepare_kernel_cred(current)`. If the daemon supplied a security context, it calls `set_security_override()` with the stored secid. The resulting credential becomes `cache->cache_cred`.

`cachefiles_determine_cache_security()` duplicates current credentials, temporarily ends the existing override, uses `set_create_files_as()` to set creation labeling from the cache root inode, replaces `cache->cache_cred`, restores the override, and checks mkdir/create permission. `-EOPNOTSUPP` from permission probing is treated as non-fatal.

## Dependencies
The file depends on Linux credential APIs, LSM helpers, inode security hooks, and the credential override wrappers defined in `internal.h`.

## Integration Points
`daemon.c` can set `cache->secid` through the `secctx` command. `cache.c` calls these functions while binding a cache. Most VFS operations in CacheFiles run under `cachefiles_begin_secure()` and `cachefiles_end_secure()` using the credentials prepared here.

## Risks
Incorrect credential handling can make CacheFiles create files with wrong labels or insufficient privileges. The function intentionally drops and restores overrides during credential replacement, so errors must leave the caller with an override still active as required by the comment.

## Test and Build Signals
Signals include successful bind with and without `secctx`, correct failures when LSM policy denies the requested context or creation rights, and created cache files/directories having expected security labels under SELinux or similar LSM configurations.
