# Research: sources/linux/fs/afs/security.c

## Purpose
`security.c` handles AFS authentication key lookup, anonymous fallback keys, per-vnode permit caching, and VFS permission checks based on AFS ACL access bits.

## Important APIs/Data Structures
- `afs_request_key()` and `afs_request_key_rcu()` obtain an RxRPC key for a cell or fall back to an anonymous null key.
- `afs_cache_permit()` records CallerAccess results returned by status-fetch operations.
- `afs_check_permit()` and `afs_permission()` validate access for a key and VFS permission mask.
- `afs_put_permits()`, `afs_clear_permits()`, and `afs_clean_up_permit_cache()` manage shared immutable permit lists.
- Global `afs_permits_cache` deduplicates identical permit arrays under a spinlock and RCU.

## Control Flow
Key lookup first requests a network-scoped RxRPC key by cell key description; if no key exists, an anonymous key is lazily allocated under `afs_key_lock`. Permit caching checks whether a vnode already has a valid entry for the key and access mask; if not, it builds a sorted replacement list, deduplicates it through the global hash, and swaps it into the vnode if callbacks did not break during the operation. Permission checking validates vnode freshness as needed, fetches status to populate permits on misses, then maps AFS ACL bits to VFS directory/file access semantics.

## Dependencies
The file depends on Linux keyrings, `key_type_rxrpc`, RxRPC null keys, RCU, hashtables, vnode callback validity, AFS status fetching, VFS permission flags, and AFS ACL bit definitions from protocol headers.

## Integration Points
`super.c` uses `afs_request_key()` during mount validation. `validation.c` and inode/status paths provide callback freshness guarantees used before trusting permits. VFS inode operations call `afs_permission()`. Module teardown in `main.c` calls `afs_clean_up_permit_cache()`.

## Risks
Permit caches must be invalidated on callback breaks or ACL changes; using stale CallerAccess would be a security bug. RCU pathwalk support must return `-ECHILD` when blocking allocation or validation is needed. Key pointer ordering is used for sorted permit lists, so comparisons must remain consistent within a running kernel. Anonymous-key creation is shared per cell and must be serialized.

## Test/Build Signals
Runtime tests should cover authenticated and anonymous access, RCU pathwalk permission checks, ACL changes that trigger callback breaks, permit-cache deduplication and cleanup, and directory versus file mask interpretation. Teardown should leave `afs_permits_cache` empty or trigger the explicit warning.
