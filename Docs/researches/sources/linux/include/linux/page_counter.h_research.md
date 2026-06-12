# Research: sources/linux/include/linux/page_counter.h

## Purpose
Defines hierarchical page counters used by memory cgroups and device-memory cgroups to track usage, limits, watermarks, and memory protection state.

## Important APIs/data structures
`struct page_counter` stores atomic usage, fail count, effective min/low protection, child usage, watermarks, limit values (`min`, `low`, `high`, `max`), parent pointer, and tracking flags. APIs initialize, read, charge, try-charge, cancel, uncharge, set limits/protection, parse memory strings, reset watermarks, and calculate protection.

## Control flow
Charging walks the counter hierarchy and fails at the first limit violation, returning the failing counter; uncharge/cancel unwinds usage. Limit setters publish new thresholds, and protection calculation derives effective min/low values from root to child counters.

## Dependencies
Depends on atomics, cacheline alignment, page size, memcg/cgroup-dmem configuration, and hierarchical cgroup state.

## Integration points
Integrates cgroup memory accounting with allocator charge paths, reclaim protection, OOM decisions, and cgroup v1/v2 memory interfaces.

## Risks
Hierarchy updates must remain balanced under failures; leaked charges or incorrect protection propagation distort reclaim and OOM behavior. Limit parsing must handle architecture-dependent max page counts.

## Test/build signals
Build signals are memcg and cgroup device-memory builds. Runtime signals include accurate usage files, fail counters when enabled, high/max enforcement, and watermarks matching observed peak usage.
