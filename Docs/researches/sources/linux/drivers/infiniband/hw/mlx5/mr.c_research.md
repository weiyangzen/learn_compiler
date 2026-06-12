# Research: sources/linux/drivers/infiniband/hw/mlx5/mr.c

## Purpose

`mr.c` implements mlx5 InfiniBand memory-region and memory-window management. It creates and destroys hardware mkeys for DMA MRs, device-memory MRs, user umem MRs, ODP MRs, dma-buf MRs, data-direct crossing MRs, FRMR-pool cached MRs, integrity MRs, and memory windows. It also maps scatterlists into descriptors for fast-registration and protection-information flows.

## Important APIs/Data Structures

- Public verbs-facing entry points include `mlx5_ib_get_dma_mr()`, `mlx5_ib_reg_user_mr()`, `mlx5_ib_reg_user_mr_dmabuf()`, `mlx5_ib_rereg_user_mr()`, `mlx5_ib_dereg_mr()`, `mlx5_ib_alloc_mr()`, `mlx5_ib_alloc_mr_integrity()`, `mlx5_ib_alloc_mw()`, `mlx5_ib_dealloc_mw()`, `mlx5_ib_map_mr_sg()`, `mlx5_ib_map_mr_sg_pi()`, `mlx5_ib_check_mr_status()`, `mlx5_ib_reg_dm_mr()`, and `mlx5_ib_advise_mr()`.
- `struct mlx5_ib_mr` wraps an `ib_mr`, the mlx5 `mmkey`, optional `ib_umem`, page size, descriptor DMA buffer, FRMR-pool key metadata, signature state, PI helper MRs, data-direct links, and ODP state.
- `struct mlx5_ib_mkey` is the driver-side mkey handle. The file assigns key variants through `assign_mkey_variant()` and creates mkeys with `mlx5_ib_create_mkey()`.
- FRMR-pool integration is supplied by `mlx5r_create_mkeys()`, `mlx5r_destroy_mkeys()`, `mlx5r_build_frmr_key()`, `mlx5r_frmr_pools_init()`, `mlx5r_frmr_pools_cleanup()`, and `mlx5_mr_cache_alloc()`.
- Access modes include PA, MTT, KSM, KLMS, MEMIC, SW ICM, and CROSSING. Helpers such as `set_mkc_access_pd_addr_fields()`, `get_mkc_octo_size()`, `get_octo_len()`, and `get_unchangeable_access_flags()` translate RDMA access flags into mlx5 mkey context fields.
- Descriptor storage is owned by `mlx5_alloc_priv_descs()` and `mlx5_free_priv_descs()`, then filled by `mlx5_set_page()`, `mlx5_set_page_pi()`, and `mlx5_ib_sg_to_klms()`.

## Control Flow

Normal user MR registration enters `mlx5_ib_reg_user_mr()`, initializes UMR resources, and chooses ODP or real memory registration. Non-ODP registration pins an `ib_umem` and calls `create_real_mr()`. Small enough regions use a cacheable free mkey from the FRMR pools and then enable/load translations through `mlx5r_umr_update_mr_pas()`. Larger regions use `reg_create()` under `slow_path_mutex` to create a populated mkey directly.

ODP registration goes through `create_user_odp_mr()`. It creates the ODP page-fault EQ on demand, handles implicit ODP as a special all-address-space MR, obtains an `ib_umem_odp` for explicit ranges, allocates a cacheable MTT mkey, stores the mkey for ODP lookup, and initializes its translations through `mlx5_ib_init_odp_mr()`.

dma-buf registration enters `mlx5_ib_reg_user_mr_dmabuf()`. The ordinary path calls `reg_user_mr_dmabuf()` with MTT access, attaches or pins the dma-buf, allocates a cacheable MR, stores non-pinned dma-buf mkeys for ODP, and initializes the mapping through `mlx5_ib_init_dmabuf_mr()`. The data-direct path requires page-aligned IOVA and no ODP, creates a pinned KSM crossed MR on the data-direct device, creates a crossing-vHCA MR that references the crossed lkey, and links the pair for paired deregistration and revocation.

Reregistration prefers in-place UMR changes. `mlx5_ib_rereg_user_mr()` validates unsupported cases, then tries `mlx5r_umr_rereg_pd_access()` for PD/access-only changes or `umr_rereg_pas()` for translation changes that fit the existing pooled mkey allocation. Otherwise it creates a replacement MR, sometimes after revoking the old mkey and transferring or releasing the old umem.

Deregistration funnels through `mlx5_ib_dereg_mr()`. Data-direct crossing MRs are torn down as a pair. Other MRs pass through `__mlx5_ib_dereg_mr()`, which waits for ODP users, cleans integrity helper MRs and PSVs, revokes or destroys the mkey, releases umem pages, frees ODP children when needed, unmaps private descriptors, and frees the MR.

Kernel-allocated fast-registration MRs are built by `__mlx5_ib_alloc_mr()`. MEM_REG uses MTT descriptors, SG_GAPS uses KLM descriptors, and INTEGRITY allocates signature state plus helper MTT/KLM MRs. `mlx5_ib_map_mr_sg()` fills descriptors for ordinary MRs; `mlx5_ib_map_mr_sg_pi()` first tries direct PA mapping, then MTT, then KLM fallback for integrity data and metadata.

## Dependencies

The file depends on Linux memory and DMA infrastructure, dma-buf reservation callbacks, RDMA umem/ODP/FRMR-pool APIs, mlx5 core mkey and PSV commands, mlx5 UMR helpers, device memory support, data-direct support, DMAH TPH steering metadata, and driver-local mlx5 IB structures. ODP-specific calls are delegated to functions implemented in `odp.c`, while UMR operations are delegated to the included UMR layer.

## Integration Points

- The verbs provider table uses these functions to implement MR, MW, dma-buf MR, reregistration, deregistration, SG mapping, integrity MR, and advise-MR operations.
- FRMR-pool callbacks let the RDMA FRMR cache create, destroy, and validate mlx5 mkeys without open-coding mlx5 command details elsewhere.
- `mlx5_ib_advise_mr()` validates advice types and forwards supported prefetch requests to the ODP prefetch implementation.
- ODP registration and cleanup share the `odp_mkeys` xarray and mkey reference counts with page-fault handling in `odp.c`.
- dma-buf invalidation calls `mlx5_ib_dmabuf_invalidate_cb()`, which zaps hardware translations and unmaps pages under the dma-buf reservation lock.
- Data-direct integration uses the data-direct device pointer, data-direct locks, `data_direct_mr_list`, and crossing/crossed MR linkage to revoke mappings when the backing device changes.

## Risks

- Mkey lifetime is shared by verbs calls, ODP page faults, prefetch work, FRMR-pool reuse, and dma-buf invalidation; missing an xarray erase, refcount wait, or private pointer clear can expose destroyed mkeys to fault handling.
- Lock ordering is delicate around `slow_path_mutex`, ODP `umem_mutex`, dma-buf reservation locks, and `data_direct_lock`.
- `mlx5r_create_mkeys()` destroys previously created handles on error with `handles[i]` while unwinding from the failing index; that path should be reviewed carefully for off-by-one behavior.
- Data-direct registration has paired crossing and crossed MRs. Partial failure, revocation, or double deregistration can leak list nodes or destroy the wrong side if `data_direct`, `dd_crossed_mr`, or `revoked` state is inconsistent.
- Reregistration may transfer ownership of `umem` between old and new MRs. Failure paths must avoid both leaks and double `ib_umem_release()`.
- PI mapping has several fallback modes with different address semantics. Incorrect `meta_length`, `pi_iova`, descriptor count, or DMA sync handling can produce silent data-integrity failures.
- Several paths depend on hardware capability bits such as ATS, relaxed ordering, TPH, crossing vHCA mkeys, and extended UMR offset; capability checks must match the mkey context fields actually programmed.

## Test/Build Signals

- Build coverage needs `CONFIG_INFINIBAND_USER_MEM`, `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, dma-buf support, FRMR pools, UMR helpers, device memory, data-direct, and integrity/PSV command support.
- Registration tests should cover DMA MR, regular user MR, ODP explicit and implicit MR, dma-buf pinned and non-pinned MR, data-direct dma-buf MR, device-memory MR modes, and failure injection around mkey creation and UMR update.
- Reregistration tests should exercise PD-only, access-only, PAS-changing fast paths, forced recreate paths, ODP/dma-buf rejection, data-direct rejection, and PH/TPH rejection.
- Deregistration tests should validate ODP mkey xarray removal, FRMR-pool push fallback to destroy, dma-buf private pointer cleanup, data-direct crossed/crossing pair cleanup, integrity helper MR cleanup, PSV destruction, and registered-page accounting.
- SG mapping tests should cover descriptor exhaustion, SG_GAPS KLM mapping, MTT page mapping, integrity data+metadata mapping, single-segment PA optimization, and DMA sync balance.
