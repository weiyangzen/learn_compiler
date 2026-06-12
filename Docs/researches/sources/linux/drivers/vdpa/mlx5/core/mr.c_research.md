# Research: sources/linux/drivers/vdpa/mlx5/core/mr.c

## Purpose
`mr.c` manages mlx5 vDPA memory regions. It converts vhost IOTLB mappings into mlx5 direct and indirect memory keys, supports DMA-wide memory keys, updates ASID-bound mappings, mirrors mappings into the control-virtqueue IOTLB, and defers memory-key destruction through a garbage-collection workqueue.

## Important APIs/data structures
Important structures are `struct mlx5_vdpa_mr`, `struct mlx5_vdpa_direct_mr`, `struct vhost_iotlb`, and command memory wrappers for create/destroy mkey commands. Key functions include `mlx5_vdpa_create_mr()`, `mlx5_vdpa_create_dma_mr()`, `mlx5_vdpa_update_mr()`, `mlx5_vdpa_put_mr()`, `mlx5_vdpa_reset_mr()`, `mlx5_vdpa_update_cvq_iotlb()`, `mlx5_vdpa_clean_mrs()`, and MR resource init/destroy functions.

## Control flow
For user mappings, `create_user_mr()` walks the IOTLB, merges adjacent maps with matching permissions, accounts for holes with null-key KLMs, creates direct chains capped by `MAX_KLM_SIZE`, creates direct mkeys asynchronously, and then creates one indirect KLM mkey over the guest address space. For DMA mappings, `create_dma_mr()` creates a PA-mode key. `mlx5_vdpa_update_mr()` swaps the active MR for an ASID and drops the old reference. When refcount reaches zero, `_mlx5_vdpa_put_mr()` moves the MR to the GC list and schedules delayed cleanup. `mlx5_vdpa_reset_mr()` clears an ASID and recreates a DMA MR for ASID 0 on devices with UID-zero UMEM support.

## Dependencies
This file depends on vhost IOTLB APIs, Linux scatter-gather and DMA mapping APIs, mlx5 command layouts and mkey helpers, async command execution from `resources.c`, and resource state from `mlx5_vdpa.h`.

## Integration points
`mlx5_vnet.c` calls MR creation and map update helpers from vDPA `.set_map`, `.reset_map`, reset, and virtqueue setup paths. Virtqueue creation stores active mkeys from `mvdev->mres.mr[]`, and `mlx5_vdpa_update_cvq_iotlb()` keeps the vringh control queue synchronized with the selected ASID.

## Risks
The IOTLB-to-SG conversion assumes physical addresses can be converted with `pfn_to_page(__phys_to_pfn(pa))`, so invalid or non-RAM mappings are dangerous. MR lifecycle is deliberately delayed; leaks are logged by `mlx5_vdpa_show_mr_leaks()` if references remain during cleanup. Hole accounting, KLM count, permissions, and direct-key cleanup must stay consistent or firmware may receive invalid mkeys. The GC delay avoids blocking rapid map changes but can hide destruction failures until later.

## Test/build signals
Build signals include successful compilation with vhost, DMA, and mlx5 command APIs. Runtime signals include successful `.set_map` with nonempty and empty IOTLBs, direct/indirect mkey creation, DMA MR creation on supported devices, CVQ IOTLB updates, vq mkey updates after map changes, and no leak warnings during device teardown.
