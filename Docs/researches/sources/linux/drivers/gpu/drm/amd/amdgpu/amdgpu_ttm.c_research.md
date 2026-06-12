# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c

## Purpose

`amdgpu_ttm.c` is the AMDGPU implementation of the DRM TTM memory-management backend. It wires AMDGPU buffer objects into TTM resource managers, GART bindings, VRAM/GTT movement, userptr population, page-table flag selection, reserved VRAM ranges, kernel SDMA copy/fill helpers, and debugfs memory access paths.

## Important APIs/Data Structures

- `amdgpu_bo_driver` is the `struct ttm_device_funcs` vtable used by TTM. It provides TT creation/populate/unpopulate/destruction, BO movement, eviction policy, I/O mapping, PFN translation, memory access, and release notifications.
- `struct amdgpu_ttm_tt` extends `struct ttm_tt` with the GEM object, GART offset, userptr address and flags, owning task, bound state, and NUMA/XCP pool id.
- `amdgpu_ttm_init()` and `amdgpu_ttm_fini()` create and destroy the global TTM device, VRAM/GTT/preempt/on-chip managers, doorbell/MMIO-remap pools, reserved VRAM BOs, and debug SDMA access BO.
- `amdgpu_bo_move()`, `amdgpu_move_blit()`, `amdgpu_ttm_copy_mem_to_mem()`, `amdgpu_copy_buffer()`, `amdgpu_ttm_clear_buffer()`, and `amdgpu_fill_buffer()` are the core move/copy/fill paths.
- `amdgpu_ttm_backend_bind()`, `amdgpu_ttm_backend_unbind()`, `amdgpu_ttm_alloc_gart()`, and `amdgpu_ttm_recover_gart()` manage GART page-table entries for TT resources.
- `amdgpu_ttm_tt_get_user_pages()`, `amdgpu_ttm_tt_set_user_pages()`, `amdgpu_ttm_tt_set_userptr()`, and related predicates expose HMM/userptr state to VM and queue restore code.
- `amdgpu_ttm_mark_vram_reserved()` and `amdgpu_ttm_unmark_vram_reserved()` materialize reserved VRAM regions as fixed kernel BOs.

## Control Flow

Initialization starts with `ttm_device_init()`, optional NUMA TTM pool setup for APP APUs, VRAM manager creation for dGPUs, visible-VRAM sizing while buffer functions are disabled, CPU aperture mapping, firmware/VGA/memory-training reserved range discovery, GTT manager setup, doorbell and MMIO-remap pools, preempt manager setup, GDS/GWS/OA pools, and a one-page SDMA debug access BO. Teardown reverses those allocations and clears reservations before `ttm_device_fini()`.

TTM movement enters `amdgpu_bo_move()`. Simple system-to-TT or TT-to-system transitions bind or unbind GART and assign resources. Special private placements such as GDS/GWS/OA/doorbell/MMIO-remap are moved with `ttm_bo_move_null()` because there is no payload to preserve. VRAM/system transitions may request a multihop through TT memory. Otherwise the driver prefers SDMA blits when buffer functions are enabled and falls back to CPU memcpy only when both old and new resources are CPU-copyable.

TT binding depends on resource type. Userptr objects pin HMM-backed user pages first. Imported dma-buf objects map their attachment into an sg table. Normal TT resources with a real GART address receive PTE flags from `amdgpu_ttm_tt_pte_flags()` and are bound with `amdgpu_gart_bind()`. Reset recovery re-emits those bindings for existing BOs.

Kernel copy/fill helpers allocate IB-backed AMDGPU jobs on scheduler entities created by `amdgpu_ttm_set_buffer_funcs_status()`. Windowed copies map non-directly-addressable source or destination spans into temporary GART windows, submit copy/fill packets, and return fences for reservation bookkeeping.

## Dependencies

- DRM TTM core: `ttm_device`, `ttm_tt`, `ttm_resource_manager`, placement validation, eviction, pool allocation, and BO movement helpers.
- AMDGPU BO, VM, GART, GMC, SDMA, fence, job, ring, resource-cursor, doorbell, RAS, HMM, and atom firmware helpers.
- Linux DMA/IOMMU/sg-table/user-access/debugfs/page APIs.
- Compile-time `CONFIG_DRM_AMDGPU_USERPTR` controls whether real userptr page acquisition is available.

## Integration Points

- `amdgpu_object` creation and validation use the TTM backend for memory placement, CPU mapping, and BO moves.
- AMDGPU VM code consumes `amdgpu_ttm_tt_pde_flags()`, `amdgpu_ttm_tt_pte_flags()`, userptr predicates, and HMM page attachment state.
- GPU reset uses GTT recovery to restore device page-table visibility after hardware loss.
- PSP/firmware and display handoff paths depend on reserved VRAM regions initialized here.
- Debugfs exposes `amdgpu_vram`, `amdgpu_iomem`, `ttm_page_pool`, and TTM manager state.
- dma-buf export/import paths need synthesized sg tables for VRAM and MMIO-remap resources.

## Risks

- GART binding state is subtle: `gtt->bound`, invalid offsets, imported sg tables, and userptr pinning must stay balanced across bind, unbind, unpopulate, and reset recovery.
- BO movement has multiple special cases and fallback paths. Incorrect copyability checks can corrupt inaccessible VRAM or fail eviction under memory pressure.
- `amdgpu_ttm_set_buffer_funcs_status()` recreates scheduler entities and adjusts the VRAM manager size. Calling it while userspace is active or reset is in flight risks stale fences or invalid placement assumptions.
- Userptr handling depends on mmap lifetime, HMM invalidation, read-only flags, and task/mm ownership. Missed invalidation can expose stale or writable mappings.
- Reserved VRAM offsets are hardware/firmware dependent. Bad size or offset calculations can hide usable VRAM or collide with firmware, VGA, or memory-training data.
- Debug memory access paths bypass normal BO APIs and can read/write device memory directly; alignment, IOMMU translation, and page ownership checks are important.

## Test/Build Signals

- Build signals include successful compilation with TTM, DMA-buf namespace import, optional userptr configuration, and references from AMDGPU BO/VM/reset code resolving.
- Initialization logs report VRAM and GTT memory ready; failure logs identify manager, pool, reservation, doorbell, MMIO-remap, or preempt setup failures.
- Runtime signals include successful BO creation/migration across VRAM/GTT/system, GART recovery after reset, and no eviction failures under memory pressure.
- Debugfs signals include readable TTM page-pool and manager files, and controlled VRAM/I/O memory reads returning expected data.
- Userptr and queue restore tests exercise HMM page pinning, `amdgpu_ttm_tt_set_user_pages()`, and TT revalidation paths.
