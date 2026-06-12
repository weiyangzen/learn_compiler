# Research: sources/linux/include/linux/compaction.h

## Purpose
Defines the public MM compaction interface used by page allocation, NUMA node setup, and kcompactd management. It names compaction priorities and result states, exposes suitability and fragmentation queries when `CONFIG_COMPACTION` is enabled, and supplies harmless stubs when compaction is absent.

## Important APIs/Data Structures
`enum compact_priority` orders direct compaction effort from synchronous full compaction through asynchronous initial priority. `enum compact_result` is the shared status vocabulary for `compact_zone()` and `try_to_compact_pages()`, and its values must stay aligned with compaction trace events. `compact_gap()` computes a free-page reserve target for migration destinations. External APIs include `extfrag_for_order()`, `fragmentation_index()`, `try_to_compact_pages()`, `compaction_suitable()`, `compaction_zonelist_suitable()`, `reset_isolation_suitable()`, `compaction_defer_reset()`, `kcompactd_run()`, `kcompactd_stop()`, and `wakeup_kcompactd()`.

## Control Flow
Allocation paths call suitability helpers before attempting direct compaction, then pass allocation constraints and priority into `try_to_compact_pages()`. Background compaction is controlled per NUMA node through kcompactd start/stop and wakeup helpers. When compaction is disabled, most calls collapse to false, zero, or no-op stubs, so callers can compile without open-coded configuration checks.

## Dependencies
The declarations depend on MM types such as `struct zone`, `pg_data_t`, `struct page`, `gfp_t`, and the forward-declared `struct alloc_context` and `struct node`. Runtime behavior is gated by `CONFIG_COMPACTION`, with sysfs NUMA registration additionally gated by `CONFIG_SYSFS` and `CONFIG_NUMA`.

## Integration Points
This header is consumed by the page allocator, reclaim/fragmentation reporting code, node hotplug/sysfs registration, and background compaction workers. The result enum is also a tracepoint contract with `include/trace/events/compaction.h`.

## Risks
Changing enum ordering or adding result states without updating trace formatting can corrupt diagnostics. Stub behavior must remain conservative because allocation code may call these helpers unconditionally. `compact_gap()` affects allocator watermarks and can alter compaction success rate or free-memory pressure.

## Test/Build Signals
Build with `CONFIG_COMPACTION=y` to validate real prototypes against MM implementations and with it disabled to validate stubs. Runtime signals include correct kcompactd wakeups, direct-compaction success/failure tracepoints, and stable allocation behavior under high-order allocation stress.
