# Research: sources/linux/drivers/gpu/drm/xe/xe_userptr.h

## Purpose
`xe_userptr.h` defines VM-level and per-VMA user pointer state plus the public API for userptr setup, pinning, repin checks, removal, destruction, and optional test invalidation.

## Important APIs/Data Structures
`struct xe_userptr_vm` contains `repin_list`, `invalidated_lock`, and `invalidated`. `struct xe_userptr` contains invalidated/repin list links, `drm_gpusvm_pages`, `mmu_interval_notifier`, embedded notifier `finish`, `xe_tlb_inval_batch`, booleans for finish/TLB state and initial bind, and optional injection state. Function declarations are provided when `CONFIG_DRM_GPUSVM` is enabled, with stubs otherwise.

## Control Flow
The header provides conditional compilation flow. With GPUSVM disabled, setup and pin functions return `-ENODEV` or no-op/zero stubs so callers can compile without feature support. With invalidation injection disabled, `xe_vma_userptr_force_invalidate()` is an empty inline.

## Dependencies
It includes Linux list/mutex/notifier/scatterlist/spinlock headers, `<drm/drm_gpusvm.h>`, and `xe_tlb_inval_types.h`. It forward-declares VM/VMA userptr types.

## Integration Points
`struct xe_vm` userptr state uses `xe_userptr_vm`. Userptr VMA objects embed `struct xe_userptr`. VM bind, exec, rebind, and teardown paths call the declared APIs to manage user memory backing.

## Risks
The comments specify strict locking rules for invalidated lists, finish state, TLB batch, and `initial_bind`; violations can race MMU invalidation with GPU access. Stub behavior must be handled by callers on builds without GPUSVM.

## Test/Build Signals
Build signals include successful compilation with GPUSVM enabled and disabled. Runtime signals include correct list transitions, notifier cleanup after GPU access is quiesced, and optional invalidation-injection behavior when configured.
