# Research: sources/linux/drivers/infiniband/hw/mlx5/umr.c

## Purpose
`umr.c` implements mlx5 UMR (User-Mode Memory Registration) operations used to update memory-key metadata and translation tables through a dedicated kernel QP. It supports enabling/disabling MRs, changing PD/access, loading MTT/KSM/PAS entries, ODP XLT updates, page-size updates, and safe dmabuf remapping.

## Important APIs/Data Structures
- Resource lifecycle APIs: `mlx5r_umr_init`, `mlx5r_umr_cleanup`, `mlx5r_umr_resource_init`, and `mlx5r_umr_resource_cleanup`.
- MR update APIs: `mlx5r_umr_revoke_mr`, `mlx5r_umr_rereg_pd_access`, `mlx5r_umr_update_mr_pas_range`, `mlx5r_umr_update_mr_pas`, `mlx5r_umr_update_data_direct_ksm_pas_range`, `mlx5r_umr_update_data_direct_ksm_pas`, `mlx5r_umr_update_xlt`, `mlx5r_umr_update_mr_page_shift`, and `mlx5r_umr_dmabuf_update_pgsz`.
- `struct mlx5r_umr_wqe` is filled with UMR control, mkey, and data segments before posting.
- `dev->umrc` stores the PD, CQ, QP, semaphore, lock, initialization lock, and recovery state for the shared UMR QP.
- `xlt_emergency_page` is a global fallback page for translation buffers when normal allocation fails.

## Control Flow
- `mlx5r_umr_init` allocates the PD and initializes the resource-init mutex. `mlx5r_umr_resource_init` lazily allocates a CQ and `MLX5_IB_QPT_REG_UMR` QP, transitions the QP through INIT/RTR/RTS, initializes a semaphore for outstanding WRs, and publishes the QP with release semantics.
- UMR posting builds a send WQE under the QP SQ lock, writes WQE segments, rings the doorbell, and waits for completion through `mlx5r_umr_post_send_wait`. Completion status drives retry/recovery behavior.
- Recovery moves the shared UMR state to RECOVER, posts a barrier/final WR, waits for flush completion, resets the QP, transitions it back to RTS, and returns the state to ACTIVE or ERR.
- Translation updates allocate an XLT buffer, DMA map it, fill MTT or KSM entries from `ib_umem` DMA blocks, submit chunks aligned to `MLX5_UMR_FLEX_ALIGNMENT`, update offsets between chunks, and unmap/free the buffer.
- ODP updates use `mlx5_odp_populate_xlt` for pages in an ODP umem and can use indirect mkeys if supported.
- Dmabuf page-size update uses a multi-step zap/update flow: make entries non-present, possibly switch to a large page size, update remaining entries, update the final page size, then restore the first zapped entries.

## Dependencies
- Uses RDMA core PD/CQ/QP APIs, `ib_umem`/ODP iterators, DMA mapping APIs, mlx5 WQE builders from `wr.h`, mlx5 mkey masks/capabilities, page-size helper functions, and local MR/device structures from `mlx5_ib.h` and `umr.h`.
- Depends on QP creation/modify logic in `qp.c` for the special UMR QP type.

## Integration Points
- MR registration/reregistration/invalidation paths call these APIs to update hardware mkeys without recreating them.
- ODP page fault and invalidation paths use `mlx5r_umr_update_xlt`.
- Dmabuf/data-direct memory paths use KSM/PAS and page-size update helpers.
- Resource cleanup is tied to device unload; comments state the UMR CQ/QP are set once and not unset during normal device lifetime.

## Risks
- Shared QP recovery and semaphore handling are concurrency-sensitive; incorrect state transitions can deadlock UMR callers or leave the device in ERR state.
- The emergency XLT page is protected by a global mutex; callers must always free through the matching helper to unlock it.
- DMA sync/unmap and temporary `sg.length` changes must be restored correctly, especially on error paths.
- Capability gates around mkey masks, relaxed ordering, atomic, page-size modification, and indirect mkeys must reject unsupported firmware combinations.
- Dmabuf page-size changes are explicitly multi-step to avoid exposing partially updated translations; reordering those steps risks stale or inconsistent DMA access.

## Test/Build Signals
- Build signals include valid WQE struct layout, mkey mask constants, ODP helpers, and UMR header declarations.
- Runtime tests should cover UMR QP lazy initialization, PD/access reregistration, revoke, normal MR PAS update, ODP XLT update, indirect XLT rejection when disabled, dmabuf zap/page-size update, emergency allocation fallback, completion failure recovery, and cleanup on device unload.
