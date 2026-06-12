# Research: sources/linux/drivers/infiniband/hw/hfi1/trace_mmu.h

## Purpose

`trace_mmu.h` declares tracepoints for HFI1 MMU interval/rbtree node lifecycle activity. It records insert, search, invalidate, evict, and release operations for memory tracking nodes.

## Important APIs/Data Structures

- `TRACE_SYSTEM hfi1_mmu` names this trace family.
- `DECLARE_EVENT_CLASS(hfi1_mmu_rb_template)` records an MMU node address, length, and current kref count.
- `DEFINE_EVENT(hfi1_mmu_rb_insert)` records node insertion.
- `TRACE_EVENT(hfi1_mmu_rb_search)` records an address/length lookup.
- `DEFINE_EVENT(hfi1_mmu_mem_invalidate)` records invalidation of an existing node.
- `DEFINE_EVENT(hfi1_mmu_rb_evict)` records eviction.
- `DEFINE_EVENT(hfi1_mmu_release_node)` records node release.

## Control Flow

Lifecycle events using `hfi1_mmu_rb_template` copy fields directly from `struct mmu_rb_node`, including `kref_read(&node->refcount)`. Search records the lookup range without a node pointer. Print output uses a consistent `MMU node addr...` format for lifecycle events and a shorter address/length format for search.

## Dependencies

- Includes Linux tracepoint and trace sequence headers plus `hfi.h`.
- Depends on `struct mmu_rb_node` fields `addr`, `len`, and `refcount`.
- Uses `kref_read()` to report reference counts.
- Included by `trace.h` and instantiated by `trace.c`.

## Integration Points

- Memory registration/cache code can emit these events around rbtree operations.
- TID/expected receive paths depend on valid memory mappings; these MMU traces provide lower-level visibility when memory invalidation interacts with receive buffers.

## Risks

- Trace output is only as accurate as the snapshot at trace time; refcounts can change immediately afterward.
- The trailing comment says `__HFI1_TRACE_RC_H`, which appears to be a copy/paste typo in the endif comment and could confuse readers, though it does not affect compilation.
- Callers must pass valid live `mmu_rb_node` pointers to lifecycle events.

## Test/Build Signals

- Build signals include available `struct mmu_rb_node` and `kref_read()`.
- Runtime signals include balanced insert/release activity, visible invalidation before eviction where expected, and search ranges matching memory registration lookups.
