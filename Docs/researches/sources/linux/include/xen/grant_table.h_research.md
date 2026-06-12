# Research: sources/linux/include/xen/grant_table.h

## Purpose
This header declares Linux's Xen grant-table API for granting other domains access to local pages and mapping/copying pages granted by other domains.

## Important APIs/Data Structures
It defines invalid grant sentinels, `NR_GRANT_FRAMES`, `struct gnttab_free_callback`, async unmap queue data, grant frame tracking, page cache state, optional DMA allocation args, `struct xen_page_foreign`, and callback type `xen_grant_fn_t`. APIs cover init/suspend/resume, foreign access grant/end/try-end, grant reference allocation/free/claim/release, free callbacks, map/unmap op setup, architecture grant mapping, auto-translated grant frames, page allocation/cache, DMA allocation, map/unmap refs sync/async, batch map/copy retry, foreign page metadata, and grant iteration/count helpers.

## Control Flow
A producer allocates grant references, fills them with `gnttab_grant_foreign_access_ref`, shares the refs, then ends access once the peer stops using them. A consumer prepares `gnttab_map_grant_ref` operations with `gnttab_set_map_op`, maps refs, uses pages, and unmaps through sync or async queues. Batch helpers retry `GNTST_eagain` operations. Iteration helpers split Linux pages into Xen page-sized grant chunks.

## Dependencies
The header includes architecture page/hypervisor headers, Xen grant-table public interfaces, Xen feature/page helpers, and Linux mm/page/kernel types. It depends on architecture implementations for mapping shared/status frames.

## Integration Points
It integrates Xen block/net/front/back drivers, shared ring setup, DMA grant allocation, unpopulated page caches, foreign page tracking, suspend/resume, and architecture-specific grant table mapping.

## Risks
Grant lifetimes are subtle: `gnttab_end_foreign_access` may return before the other side stops accessing the page, and high-order allocations are explicitly unsafe for delayed freeing. Map/unmap addresses differ for PTE-containing, PV, and HVM cases. Grant chunks use Xen page size, so Linux pages may contain multiple grant regions. Invalid reference sentinels are only unlikely values, not guaranteed impossible by Xen.

## Test/Build Signals
Build signals include compilation across PV/HVM and grant-DMA config combinations. Runtime signals include successful shared-ring grants, map/unmap status success, no leaked grant refs after disconnect, batch retry clearing `GNTST_eagain`, and page-cache accounting remaining balanced.
