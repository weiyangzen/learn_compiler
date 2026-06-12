# Research: sources/linux/mm/page_owner.c

## Purpose
`page_owner.c` records allocation and free provenance for physical pages. It stores stack depot handles, allocation metadata, free metadata, and migration reason in `page_ext`, then exposes page ownership through debugfs and dump helpers.

## Important APIs and Data Structures
- `struct page_owner` stores order, GFP mask, stack handles, timestamps, task names, PIDs/TGIDs, and last migrate reason.
- `page_owner_ops` registers per-page extension storage and initialization with the page extension subsystem.
- `__set_page_owner()`, `__reset_page_owner()`, `__split_page_owner()`, `__folio_copy_owner()`, and `__folio_set_owner_migrate_reason()` are allocator/migration hooks.
- `read_page_owner()` backs `/sys/kernel/debug/page_owner`.
- Stack aggregation uses `struct stack`, `stack_list`, and debugfs files under `page_owner_stacks`.

## Control Flow
The early `page_owner=` parameter requests stack depot initialization. During page extension init, the code creates dummy/failure/early stack handles, tags early allocated pages, links initial stack records, and enables the static key. Allocation hooks save a stack, update all page_ext records for the order, set owner flags, and increment stack counts. Free hooks save a free stack, clear allocated flags, record free task/time, and decrement the allocation stack count. Debugfs scanning skips invalid, free, buddy, and tail pages, copies owner metadata out of RCU-protected page_ext state, and formats the stack for userspace.

## Dependencies
The file depends on debugfs, stack depot, stack trace capture, page extension shared flags, memblock-era initialization, memcg lookup, migration reason names, task state, local clock timestamps, and zone/pageblock helpers.

## Integration Points
The buddy allocator and migration paths call the exported internal hooks through page owner wrappers. `pagetypeinfo_showmixedcount_print()` integrates with pagetype info reporting. `__dump_page_owner()` is used by page diagnostics to print owner state. Debugfs late init creates page and stack views when enabled.

## Risks
Stack saving can recurse into allocation, so `current->in_page_owner` routes recursive captures to a dummy handle. Debugfs scans are lock-light and can miss concurrent allocation/free transitions. Early pages use a special handle whose refcount was not incremented. Stack refcounts are manually managed and warnings indicate imbalance. Page owner is memory-heavy and disabled unless requested.

## Test/Build Signals
Build signals include `CONFIG_PAGE_OWNER`, `CONFIG_PAGE_EXTENSION`, debugfs, stack depot, and memcg. Runtime signals include `page_owner is disabled`, early allocated page counts per zone, `/sys/kernel/debug/page_owner`, stack aggregation files, refcount warnings, and page dump output containing allocation/free stack traces.
