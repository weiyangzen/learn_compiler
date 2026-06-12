# Research: sources/linux/drivers/gpu/drm/xe/xe_page_reclaim.c

## Purpose
`xe_page_reclaim.c` implements helper logic for Xe page reclaim lists (PRLs), which extend TLB invalidation with GuC-provided page reclaim/PPC flush information.

## Important APIs/Data Structures
- `xe_page_reclaim_skip()` decides whether a VMA needs page reclaim based on null VMA state and PAT-derived L3 policy.
- `xe_page_reclaim_create_prl_bo()` suballocates a GGTT BO from the tile reclaim pool, copies PRL entries into it, flushes writes, and schedules the suballocation to be freed with a TLB invalidation fence.
- `xe_page_reclaim_list_invalidate()` releases the backing page and marks the list unusable.
- `xe_page_reclaim_list_init()` initializes a list as new.
- `xe_page_reclaim_list_alloc_entries()` allocates one zeroed page for PRL entries.
- `xe_guc_page_reclaim_done_handler()` delegates completion handling to the TLB invalidation done handler.

## Control Flow
Reclaim planning can call `xe_page_reclaim_skip()` to avoid redundant PRL work for null VMAs or transient display cache policy. When a PRL is ready, `xe_page_reclaim_create_prl_bo()` computes the copy size including a terminating null entry, suballocates from `tile->mem.reclaim_pool`, copies CPU entries into GGTT-visible memory, flushes, and ties lifetime to the invalidation fence. Completion messages from GuC follow the same seqno/fence handling as TLB invalidation.

## Dependencies
The file depends on bitfield helpers, page allocation, Xe PAT L3 policy lookup, suballocated BO pools, GuC TLB invalidation types/handler, GT stats, and VMA helper predicates.

## Integration Points
TLB invalidation and VM unbind paths can attach PRLs to invalidation fences. GuC message handling calls `xe_guc_page_reclaim_done_handler()`. The abort macro in the header increments PRL aborted stats and invalidates lists.

## Risks
PRL backing storage is one page and capped by `XE_PAGE_RECLAIM_MAX_ENTRIES`; callers must respect sizing. `xe_page_reclaim_list_invalidate()` assumes entries can be put and then marks the list terminally invalid. Suballocation uses `GFP_ATOMIC`, so pool exhaustion propagates as an error in sensitive paths. Skipping based on PAT policy must match hardware flush behavior.

## Test/Build Signals
Build coverage checks GuC TLB invalidation and PAT APIs. Runtime signals include PRL aborted stats, allocation failures from the reclaim pool, and GuC completion handling through the shared TLB invalidation fence path.
