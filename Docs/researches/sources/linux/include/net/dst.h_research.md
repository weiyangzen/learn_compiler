# Research: sources/linux/include/net/dst.h

## Purpose
`dst.h` defines the protocol-independent destination cache entry used by routing, tunneling, XFRM, neighbor resolution, MTU handling, and skb destination references.

## Important APIs/data structures
The core structure is `struct dst_entry`, with device, ops, metrics, expiry, optional XFRM, input/output callbacks, flags, obsolete state, header/trailer lengths, refcount, usage stats, lwtunnel state, and uncached-list linkage. Important helpers cover metrics copy-on-write, MTU/advmss/features, reference handling (`dst_hold`, `dst_clone`, `dst_release`, `skb_dst_force/drop/copy`), tunnel RX cleanup, destination allocation/init, neighbor lookup/confirm, link failure, expiry, output/input dispatch, dst checking, XFRM lookup stubs/APIs, PMTU updates, device accessors, and blackhole dst operations.

## Control flow
Route lookup attaches a `dst_entry` to skbs or sockets. Data paths call `dst_output`/`dst_input` through indirect-call optimized callbacks. Callers hold/release references unless using no-ref skb dst encoding. Metrics are read directly or copy-on-written before modification. Obsolete routes trigger protocol-specific `ops->check`. PMTU/link/neighbor events dispatch through `dst_ops`.

## Dependencies
It depends on `dst_ops.h`, netdevice, rtnetlink, RCU, refcount/rcuref, jiffies, neighbor subsystem, lwtunnel, optional XFRM, indirect-call wrappers, and skb dst encoding from skbuff headers.

## Integration points
This is a central routing integration point for IPv4, IPv6, XFRM policy, tunnels, PMTU discovery, neighbor cache, skb forwarding, and blackhole routes.

## Risks
Reference ownership is subtle, especially `SKB_DST_NOREF` and RCU requirements in `skb_dst_force`. Cacheline placement of `__rcuref` is enforced for performance. Metrics pointer flags use low bits and require alignment. Missing ops callbacks can cause null dereferences unless guarded.

## Test/build signals
Build signals include IPv4/IPv6 routing, XFRM enabled/disabled, and lwtunnel users. Runtime validation should cover dst refcounting, route expiry/check, PMTU update, neighbor lookup, tunnel RX scrub, blackhole dst behavior, and skb clone/copy handling.
