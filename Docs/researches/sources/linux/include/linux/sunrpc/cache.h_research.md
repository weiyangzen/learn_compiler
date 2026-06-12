# Research: sources/linux/include/linux/sunrpc/cache.h

## Purpose
Defines the generic SUNRPC cache framework for authentication and identity-mapping caches with upcall, deferred request, procfs, and pipefs integration.

## Important APIs/data structures
`struct cache_head`, `struct cache_detail`, `struct cache_req`, and `struct cache_deferred_req` are central. APIs include cache lookup/update/check, pipe upcalls, registration per net namespace, creation/destruction, pipefs registration, unhashing, seq iteration, and qword parsing helpers.

## Control flow
Cache users embed `cache_head`, look up by hash, trigger an upcall for missing or pending data, optionally defer the current request, update entries from userspace, expire entries by boot-relative time, and flush or unregister cache details during teardown.

## Dependencies
Depends on krefs, slab allocation, atomics, procfs, wait queues, seq files, timekeeping, net namespaces, pipefs, and parser helpers.

## Integration points
Used by server-side auth domains, UNIX gid and export-style caches, rpc_pipefs upcall channels, and request deferral in SUNRPC services.

## Risks
Flags, refcounts, pending upcalls, and deferred requests must stay synchronized. Time conversion between wallclock and boot-relative values can invalidate entries if mishandled. Cache owners must not modify internal fields.

## Test/build signals
Auth cache upcall tests, request deferral/revisit behavior, cache flush and netns teardown, procfs/pipefs reads and writes, and KASAN/refcount reports are useful signals.
