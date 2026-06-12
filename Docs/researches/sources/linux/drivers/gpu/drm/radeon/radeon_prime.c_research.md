# Research: sources/linux/drivers/gpu/drm/radeon/radeon_prime.c

## Purpose

`radeon_prime.c` implements Radeon PRIME dma-buf sharing hooks for GEM buffer objects. It converts Radeon BO backing pages into scatter-gather tables for export, imports dma-buf scatter-gather memory as GTT-backed Radeon BOs, pins/unpins shared buffers in GTT, and blocks exporting userptr-backed objects.

## Important APIs/Data Structures

- `radeon_gem_prime_get_sg_table(struct drm_gem_object *obj)` converts a Radeon BO's TTM pages into an `sg_table` with `drm_prime_pages_to_sg`.
- `radeon_gem_prime_import_sg_table(struct drm_device *dev, struct dma_buf_attachment *attach, struct sg_table *sg)` creates a GTT-domain `struct radeon_bo` from an imported scatter-gather table and reservation object.
- `radeon_gem_prime_pin(struct drm_gem_object *obj)` pins the BO into `RADEON_GEM_DOMAIN_GTT` and increments `prime_shared_count` on success.
- `radeon_gem_prime_unpin(struct drm_gem_object *obj)` unpins the BO and decrements `prime_shared_count` if nonzero.
- `radeon_gem_prime_export(struct drm_gem_object *gobj, int flags)` rejects userptr-backed TTM objects and otherwise delegates to `drm_gem_prime_export`.
- Important structures are `struct drm_gem_object`, `struct radeon_bo`, `struct dma_buf_attachment`, `struct sg_table`, `struct dma_resv`, and `struct radeon_device`.

## Control Flow

Export scatter-gather creation starts from a GEM object, converts it to `struct radeon_bo`, and passes the BO's TTM page array and page count to DRM PRIME helper code. Full dma-buf export first checks `radeon_ttm_tt_has_userptr`; userptr BOs return `-EPERM`, while ordinary BOs go through `drm_gem_prime_export`.

Import locks the dma-buf reservation object, creates a Radeon BO sized to `attach->dmabuf->size`, page-aligned, in GTT domain, backed by the supplied `sg_table` and shared reservation object, then unlocks. On success it assigns Radeon GEM object functions, links the BO into `rdev->gem.objects` under `rdev->gem.mutex`, sets `prime_shared_count` to one, and returns the GEM base object.

Pinning and unpinning are direct lifetime helpers. Pinning requests GTT placement and only increments the share count if the pin succeeds. Unpinning always calls `radeon_bo_unpin` and avoids underflow by checking the count before decrementing.

## Dependencies

The file depends on Linux dma-buf, DRM PRIME helpers, Radeon DRM UAPI definitions, TTM TT pages, and Radeon BO/GEM helpers from `radeon.h`. It includes `radeon_prime.h` for prototypes. It also depends on reservation locking through `dma_resv_lock`/`dma_resv_unlock` and on the global Radeon GEM object list.

## Integration Points

- These functions are intended to be wired into Radeon GEM/driver PRIME operation tables.
- Imported dma-bufs become Radeon BOs in the GTT domain and join `rdev->gem.objects`, making them visible to shared BO management such as PM VRAM unmapping scans.
- Exported BOs use standard DRM PRIME dma-buf infrastructure after Radeon-specific userptr validation.
- Pin/unpin integrate dma-buf attachment lifetime with Radeon memory placement and `prime_shared_count` bookkeeping.

## Risks

- `radeon_gem_prime_get_sg_table` assumes `bo->tbo.ttm`, `pages`, and `num_pages` are valid; misuse on inappropriate BOs could fail or dereference invalid backing state.
- Import must keep reservation-object locking balanced around `radeon_bo_create`; changes in BO creation semantics could require different locking.
- The imported BO is added to the GEM object list after creation. Failure paths after list insertion would need careful cleanup, though the current code has no later fallible step.
- Incorrect `prime_shared_count` handling can lead to unbalanced pins or lifetime assumptions for shared buffers.
- Blocking userptr export avoids exposing process-owned pages through dma-buf; relaxing that check would have security and lifetime implications.

## Test/Build Signals

- Compile signal is successful linkage against DRM PRIME, dma-buf, TTM, and Radeon GEM helpers.
- Functional signals include successful PRIME export/import between DRM devices, correct GTT pinning during sharing, balanced unpin after detach, and `-EPERM` for userptr-backed GEM export.
- Stress tests should cover repeated import/export cycles, failed BO creation, concurrent reservation users, and object teardown with nonzero or zero `prime_shared_count`.
