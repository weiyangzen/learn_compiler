# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.h

## Purpose

`amdgpu_ttm.h` declares the AMDGPU TTM memory-management interface shared across the driver. It defines private TTM placement IDs, memory-manager state, reservation metadata, copy flag encoding, and the exported functions used by BO, VM, reset, firmware, userptr, and debug code.

## Important APIs/Data Structures

- Private placements extend TTM with `AMDGPU_PL_GDS`, `AMDGPU_PL_GWS`, `AMDGPU_PL_OA`, `AMDGPU_PL_PREEMPT`, `AMDGPU_PL_DOORBELL`, and `AMDGPU_PL_MMIO_REMAP`.
- `struct amdgpu_gtt_mgr` wraps a TTM resource manager, `drm_mm`, and spinlock for GTT address-space allocation.
- `struct amdgpu_ttm_buffer_entity` combines a DRM scheduler entity, lock, GART window node, and two window offsets used by copy/clear/move jobs.
- `enum amdgpu_resv_region_id` and `struct amdgpu_vram_resv` describe fixed VRAM reservations for stolen VGA, firmware, firmware accounting, driver accounting, and memory training.
- `struct amdgpu_mman` is the per-device memory-management aggregate: TTM device, optional pools, CPU aperture mapping, buffer-function state, copy/clear/move entities, VRAM/GTT/preempt managers, reservation slots, and the SDMA debug access BO.
- `struct amdgpu_copy_mem` and `AMDGPU_COPY_FLAGS_*` encode copy endpoints and compression/TMZ/data-format flags.

## Control Flow

The header divides memory management into resource-manager lifecycle, reservation lifecycle, movement helpers, userptr helpers, and debugfs setup. Driver startup calls `amdgpu_ttm_init()`, manager-specific init functions, and reservation helpers. Runtime BO validation and movement call GART allocation, copy/fill, PTE/PDE flag, and CPU-visible checks. Reset paths call GART recovery and resource eviction. Shutdown calls `amdgpu_ttm_fini()` and manager-specific fini functions.

Inline helpers provide small address translations. `amdgpu_compute_gart_address()` combines GMC GART base, offset, and page index, while `amdgpu_gtt_node_to_byte_offset()` turns a `drm_mm_node` start page into a byte offset. When `CONFIG_DRM_AMDGPU_USERPTR` is off, `amdgpu_ttm_tt_get_user_pages()` becomes an inline `-EPERM` stub so callers can compile without HMM userptr support.

## Dependencies

- DRM scheduler and TTM placement headers define `drm_sched_entity`, `ttm_device`, `ttm_resource_manager`, and placement constants.
- AMDGPU VRAM manager, HMM, and GMC headers provide memory-domain and userptr support.
- Linux DMA direction types are used for sg-table allocation/free APIs.
- Many declarations depend on `struct amdgpu_device`, `struct amdgpu_bo`, `struct ttm_buffer_object`, `struct ttm_resource`, and related driver types declared in broader AMDGPU headers.

## Integration Points

- BO creation and placement code uses the placement IDs, `amdgpu_mman`, and GTT/VRAM manager APIs.
- VM code consumes `amdgpu_ttm_tt_pde_flags()`, `amdgpu_ttm_tt_pte_flags()`, userptr predicates, and user-page state setters.
- SDMA and kernel memory operations call `amdgpu_copy_buffer()`, `amdgpu_ttm_clear_buffer()`, `amdgpu_fill_buffer()`, and `amdgpu_ttm_next_clear_entity()`.
- Firmware and PSP flows reserve VRAM through `amdgpu_ttm_init_vram_resv()` and `amdgpu_ttm_mark_vram_reserved()`.
- dma-buf export paths use VRAM and MMIO-remap sg-table helpers.

## Risks

- Placement IDs must remain consistent with TTM private ranges and all manager registration calls. Adding a placement without manager and move-policy support can break validation or mmap.
- `struct amdgpu_mman` is widely shared and has mixed lifetime domains: TTM device, GPU scheduler entities, BO reservations, debug buffers, and CPU aperture mappings must be initialized and destroyed in a compatible order.
- Copy flag bitfields are compact; incorrect masks or shifts can silently alter compression, TMZ, or format behavior passed to packet emitters.
- Reservation IDs are array indexes. Incorrect bounds handling or reuse can release the wrong fixed BO.
- The non-userptr stub returns `-EPERM`; callers must treat it as a feature-disabled result, not as transient failure.

## Test/Build Signals

- Build signal: this header must compile under both userptr-enabled and userptr-disabled configurations.
- Link signal: all declared non-inline functions are expected from the TTM, GTT manager, VRAM manager, preempt manager, or debugfs implementation files.
- Runtime signal: successful TTM startup should populate `adev->mman` managers and allow BOs in VRAM, GTT, doorbell, preempt, and MMIO-remap placements where supported.
- Feature signal: userptr tests should be skipped or fail with permission-like errors when `CONFIG_DRM_AMDGPU_USERPTR` is disabled.
