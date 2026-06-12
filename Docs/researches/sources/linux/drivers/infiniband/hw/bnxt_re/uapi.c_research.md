# Research: sources/linux/drivers/infiniband/hw/bnxt_re/uapi.c

## Purpose
`uapi.c` registers Broadcom `bnxt_re` provider-specific RDMA uverbs objects and methods. It gives userspace access to driver notification, doorbell page allocation, toggle memory mapping for CQ/SRQ resources, per-object doorbell-region allocation, and the default doorbell region associated with a userspace context.

## Important APIs/Data Structures
- `bnxt_re_search_for_cq()` and `bnxt_re_search_for_srq()` search `rdev->cq_hash` and `rdev->srq_hash` for resource IDs used by toggle-memory requests.
- `BNXT_RE_METHOD_NOTIFY_DRV` obtains the active `ib_ucontext`, derives `bnxt_re_ucontext`, and calls `bnxt_re_pacing_alert()`.
- `BNXT_RE_METHOD_ALLOC_PAGE` handles `BNXT_RE_ALLOC_WC_PAGE`, `BNXT_RE_ALLOC_DBR_BAR_PAGE`, and `BNXT_RE_ALLOC_DBR_PAGE`, returning mmap offset, length, and DPI data through uverbs attributes.
- `alloc_page_obj_cleanup()` removes the mmap entry and releases a write-combining DPI when the allocated page object is destroyed.
- `BNXT_RE_METHOD_GET_TOGGLE_MEM` maps CQ or SRQ toggle pages by resource ID and returns mmap page, length, and offset.
- `BNXT_RE_METHOD_DBR_ALLOC` allocates a user-controlled DPI via `bnxt_qplib_alloc_uc_dpi()`, inserts a `BNXT_RE_MMAP_UC_DB` mmap entry, and returns `struct bnxt_re_db_region` plus mmap offset.
- `BNXT_RE_METHOD_GET_DEFAULT_DBR` returns the context default `struct bnxt_re_db_region`.
- `bnxt_re_uapi_defs[]` chains all named uverbs objects into the provider UAPI definition table.

## Control Flow
Each handler starts by retrieving the current `ib_ucontext` from the uverbs attribute bundle and converting it to `bnxt_re_ucontext`. Allocation paths validate input attributes, select a mapping or allocate a DPI, insert a `bnxt_re_user_mmap_entry`, attach it to the uobject, finalize IDR object creation, and copy result attributes back to userspace. Destroy methods are declared with IDR handles and route cleanup through the object cleanup functions. Global methods, such as notify and default DBR lookup, do not create IDR objects.

## Dependencies
- RDMA uverbs infrastructure: `uverbs_attr_bundle`, `UVERBS_HANDLER`, `DECLARE_UVERBS_NAMED_METHOD`, IDR objects, attribute copy helpers, and `rdma_user_mmap_entry_remove()`.
- Broadcom ABI definitions from `<rdma/bnxt_re-abi.h>` for method IDs, object IDs, enums, and `struct bnxt_re_db_region`.
- Driver internals from `roce_hsi.h`, `qplib_res.h`, `qplib_sp.h`, `qplib_fp.h`, `qplib_rcfw.h`, `bnxt_re.h`, and `ib_verbs.h`.
- Kernel allocation and hash helpers, including `kzalloc_obj()`, `kfree()`, and `hash_for_each_possible()`.

## Integration Points
- Exposes the provider-specific object tree through `bnxt_re_uapi_defs[]`, which the RDMA core uses when registering the device.
- Integrates with mmap support through `bnxt_re_mmap_entry_insert()` and `bnxt_re_user_mmap_entry`.
- Integrates with qplib DPI management through `bnxt_qplib_alloc_dpi()`, `bnxt_qplib_dealloc_dpi()`, `bnxt_qplib_alloc_uc_dpi()`, and `bnxt_qplib_free_uc_dpi()`.
- Depends on CQ/SRQ creation code populating `rdev->cq_hash`, `rdev->srq_hash`, `uctx_cq_page`, and `uctx_srq_page`.
- Connects userspace libraries to doorbell pacing and push-doorbell capabilities through mmap offsets and DPI numbers.

## Risks
- In `BNXT_RE_METHOD_ALLOC_PAGE`, `dpi` is only assigned on the WC-page path but is copied out for all allocation types; non-WC cases rely on implicit stack state unless the ABI treats the output as unused.
- Error paths after `uverbs_finalize_uobj_create()` can return failures after the uobject has been finalized, so cleanup ownership and userspace-visible partial results must be audited carefully.
- CQ/SRQ lookup does not show locking in this file; lifetime safety depends on surrounding uverbs/resource serialization.
- Mapping raw device or pacing pages into userspace makes length, offset, and mmap flag correctness security-sensitive.
- Cleanup for `bnxt_re_dbr_cleanup()` frees the DPI but does not free the allocated `bnxt_re_dbr_obj` in this file, so ownership must be confirmed in the uverbs object lifecycle.

## Test/Build Signals
- Build with the `bnxt_re` provider enabled to validate named-uverbs declarations, ABI IDs, and qplib symbols.
- Exercise userspace verbs/provider tests that allocate and destroy WC pages, DBR BAR/page mappings, toggle-memory handles, UC DBRs, and default DBR queries.
- Negative tests should cover unsupported allocation types, missing CQ/SRQ resource IDs, disabled DB push mode, failed mmap entry insertion, and failed DPI allocation.
- Runtime teardown tests should verify that mmap entries and DPI resources are released after destroy, process exit, and error paths.
