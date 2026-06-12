# Research: sources/linux/drivers/xen/xen-front-pgdir-shbuf.c

## Purpose
This file implements a reusable Xen shared-buffer helper based on a page directory of grant references. It supports both frontend-owned buffers granted to a backend and backend-owned buffers whose grants are supplied back through the directory.

## Important APIs and Data Structures
Exported APIs are `xen_front_pgdir_shbuf_alloc()`, `free()`, `map()`, `unmap()`, and `get_dir_start()`. `struct xen_page_directory` stores a next-directory-page grant ref plus variable grant-ref entries. Internal `struct xen_front_pgdir_shbuf_ops` selects backend-allocated versus locally allocated behavior. State lives in `struct xen_front_pgdir_shbuf` and configuration in `struct xen_front_pgdir_shbuf_cfg`.

## Control Flow
Allocation chooses backend or local ops, calculates required grant refs, allocates the gref array and page-directory storage, grants directory pages, optionally grants data pages, and fills directory pages with either data-page refs or links only. Local buffers need no map/unmap. Backend-allocated buffers read data-page refs from the directory, build grant map ops for caller-provided pages, store map handles, and unmap them later with `gnttab_unmap_refs()`. Free ends all foreign-access grants and releases arrays.

## Dependencies
The file depends on Xen grant table APIs, Xenbus device peer IDs, Xen page-to-GFN conversion, balloon/page helpers, and the public `<xen/xen-front-pgdir-shbuf.h>` data structures.

## Integration Points
Frontend drivers for Xen protocols can use this helper to advertise a page-directory grant ref to their backend. The backend follows the common Xen page-directory ABI used by multiple para-virtual protocols and either maps frontend pages or fills the directory with backend grants.

## Risks
Grant reference accounting must match directory pages plus data pages exactly. Backend mapping saves handles even on partial errors so cleanup can unmap what succeeded. Invalid grant handles, failed grant allocation, or missing `gnttab_free_grant_references()` on early claim failure can leak grant resources. The helper assumes caller-provided pages and `xb_dev` remain valid through map/unmap/free.

## Test and Build Signals
Build requires Xen grant table and Xenbus support. Runtime signals include valid first directory grant from `get_dir_start()`, successful map/unmap for backend-allocated buffers, grant cleanup on allocation failure, and correct directory contents for buffer sizes spanning multiple directory pages.
