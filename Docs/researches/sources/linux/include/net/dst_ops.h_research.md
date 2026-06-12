# Research: sources/linux/include/net/dst_ops.h

## Purpose
`dst_ops.h` defines protocol-specific operations and accounting for destination cache entries.

## Important APIs/data structures
The main structure is `struct dst_ops`, containing family, garbage-collection threshold, callbacks for GC/check/default_advmss/MTU/metrics COW/destroy/ifdown/negative advice/link failure/PMTU update/redirect/local_out/neighbor lookup/confirm, a kmem cache pointer, and a per-CPU entry counter. Inline APIs manage fast/slow entry count reads, batched adds, counter initialization, and destruction.

## Control flow
Protocol routing implementations create a `dst_ops` table and attach it to `dst_entry` objects. Generic dst code calls these callbacks for lifecycle, validation, MTU, neighbor, and route event behavior while maintaining per-CPU entry counts.

## Dependencies
It depends on Linux types, per-CPU counters, cacheline alignment, and forward declarations for dst, netdevice, skb, socket, and net namespace types.

## Integration points
This header connects generic `dst_entry` code with IPv4, IPv6, blackhole, and tunnel route implementations.

## Risks
Missing or incorrect callbacks affect common routing behavior. Per-CPU counter lifecycle must match ops registration/unregistration. `DST_PERCPU_COUNTER_BATCH` controls accounting batching and can affect GC threshold responsiveness.

## Test/build signals
Build coverage comes from route families defining `dst_ops`. Runtime tests should cover route allocation/destruction, route validation, PMTU, redirects, neighbor lookup, and dst entry accounting.
