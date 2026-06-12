# Research: sources/linux/fs/nfs/dns_resolve.c

## Purpose
`dns_resolve.c` resolves NFS hostnames into socket addresses. It supports two build modes: direct kernel DNS resolver use when `CONFIG_NFS_USE_KERNEL_DNS` is enabled, or a SUNRPC cache/upcall mechanism that asks userspace through rpc_pipefs and stores per-network-namespace DNS cache entries.

## Important APIs and Data Structures
The shared public API is `nfs_dns_resolve_name(struct net *net, char *name, size_t namelen, struct sockaddr_storage *ss, size_t salen)`. In the userspace-upcall mode the file also defines `nfs_dns_resolver_cache_init()`, `nfs_dns_resolver_cache_destroy()`, `nfs_dns_resolver_init()`, and `nfs_dns_resolver_destroy()`.

The userspace cache stores `struct nfs_dns_ent`, which embeds `struct cache_head` and contains `hostname`, `namelen`, resolved `sockaddr_storage`, address length, and RCU head. `nfs_dns_resolve_template` describes the SUNRPC cache operations: allocate, initialize, update, match, parse userspace replies, show cache entries, format requests, and perform upcalls.

## Control Flow
With kernel DNS enabled, `nfs_dns_resolve_name()` calls `dns_query()`, converts the returned textual address with `rpc_pton()`, frees the resolver buffer, and returns the binary address length or `-ESRCH`.

Without kernel DNS, lookup builds a temporary `nfs_dns_ent` key and calls `do_cache_lookup_wait()` on the per-net `nn->nfs_dns_resolve` cache. The wait path allocates a deferred cache request, triggers `cache_check()`, waits for an upcall if the cache returns `-EAGAIN`, then retries with `do_cache_lookup_nowait()`. Successful results copy the cached address to the caller if the destination is large enough; negative cache entries become `-ESRCH`.

Userspace responses enter through `nfs_dns_parse()`, which expects an address qword, hostname qword, and TTL. It converts the address with `rpc_pton()`, records negative entries when conversion yields length zero, sets expiry from `seconds_since_boot()`, and updates the cache item. `nfs_dns_resolver_init()` registers per-net cache operations and an rpc_pipefs notifier so the cache is attached/detached as pipefs mounts appear.

## Dependencies
The kernel DNS path depends on `<linux/dns_resolver.h>`. The upcall path depends on SUNRPC cache infrastructure, rpc_pipefs notification, NFS cache helper functions from `cache_lib.h`, per-network NFS state from `netns.h`, qword parsing, socket address conversion helpers, RCU freeing, and module reference management.

## Integration Points
The resolver is initialized and destroyed by NFS client module setup/teardown. Per-network namespaces receive a `cache_detail` stored in `struct nfs_net`. NFSv4 code can resolve server-provided hostnames, especially referrals or pNFS-related targets, by calling `nfs_dns_resolve_name()`. rpc_pipefs mount events expose the upcall cache to userspace resolver helpers.

## Risks
The two build modes have different initialization contracts: kernel DNS mode bypasses the cache entirely. The userspace parser trusts strict newline-terminated qword records and rejects zero TTLs. Address buffer sizing returns `-EOVERFLOW`, so callers must supply enough room for IPv4 or IPv6 addresses. Cache entries are RCU-freed and reference-counted through SUNRPC cache APIs; missing `cache_put()` calls would leak. Upcall failures, stale TTLs, negative entries, or missing rpc_pipefs registration can surface as hostname resolution failures.

## Test and Build Signals
Build both `CONFIG_NFS_USE_KERNEL_DNS=y` and disabled configurations. Runtime signals include successful IPv4/IPv6 hostname resolution, negative DNS entries becoming `-ESRCH`, cache TTL expiration, rpc_pipefs mount/unmount registration, network namespace creation/destruction, and userspace resolver response parsing. Fault injection around malformed cache lines, short destination buffers, and resolver timeout paths would exercise the main error handling.
