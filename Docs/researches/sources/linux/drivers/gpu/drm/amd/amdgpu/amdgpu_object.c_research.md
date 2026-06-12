# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_object.c

## Purpose

`amdgpu_object.c` implements AMDGPU buffer object operations on top of DRM GEM and TTM. It is the allocation, placement, mapping, pinning, metadata, movement-notification, release-wipe, fence-wait, and GPU-address utility layer used by GEM ioctls and by internal kernel clients such as firmware buffers, rings, VM page tables, display scanout, and ISP/V4L2 imports.

## Important APIs/data structures

- Creation APIs: `amdgpu_bo_create`, `amdgpu_bo_create_user`, `amdgpu_bo_create_vm`, `amdgpu_bo_create_reserved`, `amdgpu_bo_create_kernel`, `amdgpu_bo_create_kernel_at`, and `amdgpu_bo_create_isp_user`.
- Destruction/free APIs: `amdgpu_bo_destroy`, `amdgpu_bo_user_destroy`, `amdgpu_bo_free_kernel`, and `amdgpu_bo_free_isp_user`.
- Placement and memory accounting: `amdgpu_bo_placement_from_domain`, `amdgpu_bo_validate_size`, `amdgpu_bo_mem_stats_placement`, and `amdgpu_bo_get_preferred_domain`.
- CPU/GPU access helpers: `amdgpu_bo_kmap`, `amdgpu_bo_kptr`, `amdgpu_bo_kunmap`, `amdgpu_bo_gpu_offset`, `amdgpu_bo_gpu_offset_no_check`, and `amdgpu_bo_fb_aper_addr`.
- Pinning and synchronization: `amdgpu_bo_pin`, `amdgpu_bo_unpin`, `amdgpu_bo_fence`, `amdgpu_bo_sync_wait_resv`, and `amdgpu_bo_sync_wait`.
- User metadata/tiling: `amdgpu_bo_set_tiling_flags`, `amdgpu_bo_get_tiling_flags`, `amdgpu_bo_set_metadata`, and `amdgpu_bo_get_metadata`.
- The file operates on `struct amdgpu_bo`, `struct amdgpu_bo_user`, `struct amdgpu_bo_vm`, `struct amdgpu_bo_param`, `struct ttm_buffer_object`, `struct ttm_placement`, `struct ttm_place`, `struct ttm_resource`, and `struct dma_resv`.

## Control flow

Object creation normalizes size and alignment by domain, validates capacity against the TTM manager, allocates a sized AMDGPU BO wrapper, initializes its GEM object, computes placement, and calls `ttm_bo_init_reserved`. Optional VRAM clearing schedules a clear fence before unreserving. User and VM creation are thin wrappers that select a larger container object and, for user BOs, a metadata-aware destroy callback.

Kernel creation flows through `amdgpu_bo_create_reserved`: allocate if needed, reserve, pin, allocate GART backing, optionally map to CPU, and return the BO still reserved. `amdgpu_bo_create_kernel` then unreserves it. Freeing reverses this by reserving, unmapping, unpinning, unreserving, dropping the GEM reference, and clearing returned addresses.

Pinning rejects userptr-backed BOs, narrows placement to preferred/import-compatible domains, forces CPU-visible placement when CPU access is allowed, validates placement, then increments TTM pin state and AMDGPU pinned-byte counters. Unpinning decrements TTM pin state, unpins imported dma-bufs when the last pin is gone, and subtracts counters.

Movement and release callbacks integrate with TTM. `amdgpu_bo_move_notify` invalidates VM mappings, unmaps stale kernel mappings, invalidates exported dma-buf mappings, and traces the move. `amdgpu_bo_release_notify` handles KFD eviction cleanup and can wipe VRAM before release when `AMDGPU_GEM_CREATE_VRAM_WIPE_ON_RELEASE` is set.

## Dependencies

- DRM/GEM and PRIME/dma-buf: GEM object lifetime, mmap offsets, imported/exported buffer handling, and dma-buf pin/invalidate operations.
- TTM: buffer object initialization, reservation, resource managers, placement validation, kernel mappings, pin counts, and resource movement.
- AMDGPU memory management: VRAM manager visibility accounting, TTM/GART allocation helpers, memory-domain starts, and VRAM reservation/clear helpers.
- AMDGPU VM and KFD: VM invalidation on moves and KFD release/eviction-fence cleanup.
- Linux synchronization primitives: `dma_resv`, `dma_fence`, atomics, and tracing.

## Integration points

- GEM ioctl paths use user BO creation, tiling, metadata, mmap offset, and reservation helpers.
- Internal firmware/ring/PSP paths rely on `amdgpu_bo_create_kernel`, `amdgpu_bo_free_kernel`, GPU offsets, and CPU mappings.
- Display scanout and other fixed-address users rely on pinning and visible VRAM rules.
- VM code consumes move notifications and `struct amdgpu_bo_vm` storage.
- Debugfs can call `amdgpu_bo_print_info` when `CONFIG_DEBUG_FS` is enabled.
- Memory statistics use `amdgpu_bo_mem_stats_placement` to collapse preferred-domain masks to one reporting placement.

## Risks

- Reservation rules are strict: many helpers assume the BO is reserved or pinned; violating this can race TTM movement or make GPU offsets unstable.
- Placement rules combine domains, CPU visibility, contiguous VRAM, import status, and XCP memory partitions; incorrect flags can cause unexpected migration failures.
- `amdgpu_bo_create` returns directly on `ttm_bo_init_reserved` failure after allocating `bo`, so readers should verify whether TTM destroy/error paths own cleanup before changing that area.
- Release wiping is best-effort and skipped during suspend or unplug; changes must avoid leaking VRAM while also not blocking teardown paths.
- Metadata and tiling helpers assume non-kernel `amdgpu_bo_user` layout and use `BUG_ON` for misuse.
- Pin counters and imported dma-buf pin/unpin must stay balanced across all error paths.

## Test/build signals

- Build coverage requires AMDGPU, DRM GEM, TTM, dma-buf, and relevant architecture WC helpers.
- Runtime signals include VRAM/GTT allocation success, debug logs from failed reserve/pin/map paths, TTM move traces, and pinned-byte counters.
- Useful stress areas are BO creation/free, CPU faults on non-visible VRAM, imported dma-buf pinning, VRAM wipe-on-release, suspend/unplug teardown, and debugfs BO dumps.
- `CONFIG_DEBUG_FS`, `CONFIG_MMU_NOTIFIER`, architecture write-combining support, SR-IOV/APU flags, and XCP memory partition configuration change compiled or runtime behavior.
