# Research: sources/linux/drivers/gpu/drm/radeon/radeon_object.h

## Purpose
This header declares the Radeon BO and suballocator APIs and provides small inline helpers for reservation, memory-domain conversion, GPU offsets, sizes, mmap offsets, and suballocation addressing.

## Important APIs/data structures
- `radeon_mem_type_to_domain()` maps TTM memory types to Radeon GEM domains.
- `radeon_bo_reserve()` and `radeon_bo_unreserve()` wrap TTM reservation.
- `radeon_bo_gpu_offset()`, `radeon_bo_size()`, `radeon_bo_ngpu_pages()`, `radeon_bo_gpu_page_alignment()`, and `radeon_bo_mmap_offset()` expose common BO properties.
- External declarations cover BO create/map/ref/pin/evict/init/validate/tiling/move/fault/fence functions.
- Suballocation helpers `to_radeon_sa_manager()`, `radeon_sa_bo_gpu_addr()`, and `radeon_sa_bo_cpu_addr()` work with `struct drm_suballoc`.
- SA manager declarations cover init/fini/start/suspend/new/free/debug dump.

## Control flow
Inline control flow is limited to domain switches and reservation error handling. GPU-offset calculation adds the BO resource page offset to the device's VRAM or GTT base depending on TTM memory type. Suballocation address helpers add the suballocation offset to the manager's GPU or CPU base.

## Dependencies
The header includes `drm/radeon_drm.h` and `radeon.h`, and relies on TTM, GEM, DRM VMA node, DMA reservation, Radeon device, BO, SA manager, and fence types declared by those headers.

## Integration points
Most Radeon memory users include this header rather than calling TTM directly. `radeon_ib.c` uses the SA helpers for IB pool addresses. KMS and CRTC code reserve/pin/unpin scanout BOs via these APIs. MMU notifier code uses `radeon_bo_size()` and object code implements the declarations.

## Risks
Inline helpers assume valid BO resources; callers must reserve or pin where required by comments. Reservation errors propagate `-ERESTARTSYS` for interruptible waits and log other failures. GPU offset calculation must match memory-controller base programming. SA address helpers assume the suballocator manager is correctly initialized and mapped.

## Test/build signals
Compile-time users should type-check against `radeon_object.c` definitions. Runtime coverage is indirect through BO allocation, scanout, IB suballocation, command submission validation, and debugfs SA dump paths.
