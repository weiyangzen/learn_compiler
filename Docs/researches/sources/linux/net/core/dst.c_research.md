# Research: sources/linux/net/core/dst.c

## Purpose
`dst.c` implements protocol-independent destination cache object allocation, initialization, reference release, device shutdown handling, metrics copy-on-write, blackhole destination operations, and metadata destination allocation/free helpers.

## Important APIs/data structures
- `dst_default_metrics` is the read-only default metrics object with a permanent refcount.
- `dst_init()` initializes a `struct dst_entry` with ops, device reference, metrics, discard input/output, refcount, flags, and accounting.
- `dst_alloc()`, `dst_release()`, and `dst_release_immediate()` manage allocation and refcounted destruction.
- `dst_dev_put()` marks a destination dead, swaps it to `blackhole_netdev`, and redirects input/output to discard functions.
- Metrics helpers include `dst_cow_metrics_generic()` and `__dst_destroy_metrics_generic()`.
- Metadata helpers include `metadata_dst_alloc()`, `metadata_dst_free()`, `metadata_dst_alloc_percpu()`, and `metadata_dst_free_percpu()`.

## Control flow
Allocation optionally triggers `ops->gc()` when count exceeds threshold, allocates from the ops cache, and calls `dst_init()`. Release paths drop the RCU ref; when it reaches zero they decrement destination accounting and either schedule RCU destruction or destroy immediately. Destruction invokes protocol-specific destroy ops, drops the netdevice reference, releases lightweight tunnel state, frees metadata or cache memory, and immediately releases an XFRM child if present.

Metrics copy-on-write allocates a private metrics block, copies the old metrics, and installs it with `cmpxchg()`. If another writer wins, the new block is freed and the winner is used when mutable. Metadata destination allocation initializes a destination with blackhole ops and metadata flags, then frees any embedded dst cache or XFRM original destination on cleanup.

## Dependencies
The file depends on workqueue, MM/slab, netdevice, skbuff, net namespace, prefetch, lightweight tunnels, XFRM, `net/dst.h`, and `net/dst_metadata.h`. Optional behavior is guarded by `CONFIG_XFRM`, `CONFIG_IP_ROUTE_CLASSID`, and `CONFIG_DST_CACHE`.

## Integration points
Destination objects are shared by route, tunnel, XFRM, and skb output paths. `dst_cache.c` is invoked when releasing tunnel metadata destinations under `CONFIG_DST_CACHE`. `dst_dev_put()` integrates with netdevice down/unregister handling by blackholing stale route destinations.

## Risks
Reference and RCU lifetime correctness are critical. Device references must move atomically to `blackhole_netdev` during teardown. Metrics use lockless compare-exchange and can leak or double-free if flags are mishandled. Metadata destinations use `dst_init()` with a NULL device and blackhole ops, so consumers must respect metadata flags and not treat them as normal route destinations.

## Test/build signals
The file exports core destination APIs for protocol modules. There are no direct tests in the listed subset. Build-time signals include optional XFRM, route classid, and dst cache paths.
