# Research: sources/linux/drivers/gpu/drm/xe/xe_userptr.c

## Purpose
`xe_userptr.c` implements user pointer VMA page pinning, MMU interval notifier invalidation, deferred TLB invalidation completion, repin-list management, setup/removal, and test-only forced invalidation. It bridges CPU memory invalidation events with GPU VM rebinding and page unmapping.

## Important APIs/Data Structures
Core objects are `struct xe_userptr_vma`, `struct xe_userptr`, `struct xe_vm`, and `struct drm_gpusvm_pages`. Public functions include `xe_vma_userptr_check_repin()`, `__xe_vm_userptr_needs_repin()`, `xe_vma_userptr_pin_pages()`, `xe_vm_userptr_pin()`, `xe_vm_userptr_check_repin()`, `xe_userptr_setup()`, `xe_userptr_remove()`, and `xe_userptr_destroy()`. The notifier ops are `xe_vma_userptr_invalidate_start()` and `xe_vma_userptr_invalidate_finish()`.

## Control Flow
Setup initializes list links and inserts an MMU interval notifier over the current process MM. Pinning calls `drm_gpusvm_get_pages()` with read-only/device-private/mixed-page context. Invalidation start rejects non-blockable ranges, takes the gpusvm notifier write lock, updates the notifier sequence, moves non-fault-mode VMAs to the invalidated list, enables software signaling on bookkeeping fences, and either invalidates immediately or returns an embedded finish object for deferred completion. Finish later waits for any submitted TLB batch or performs invalidation/unmap, then traces completion.

## Dependencies
The file depends on Linux MMU interval notifiers, `drm_gpusvm`, DMA reservation fences, Xe SVM helpers, VM locking/reservation helpers, TLB invalidation batching, and BO/VMA tracepoints from `xe_trace_bo.h`.

## Integration Points
VM exec and rebind workers use advisory and locked repin checks. VM revalidation calls `xe_vm_userptr_pin()` to move invalidated VMAs to a repin list, pin pages, and move VMAs to the VM rebind list. MMU notifier callbacks are invoked by the core MM when CPU mappings change. Fault-mode VMs use TLB invalidation rather than rebind-list movement.

## Risks
Locking is subtle: notifier callbacks require correct combinations of VM lock, notifier lock, and reservation object ownership. The embedded `finish` object allows only one deferred invalidation user at a time. Error handling around `-EFAULT` must remove stale repin/rebind links and invalidate the VMA after pending binds complete. Non-blockable invalidations return false and rely on MMU notifier retry behavior.

## Test/Build Signals
Build coverage depends on `CONFIG_DRM_GPUSVM` and optional invalidation injection. Runtime signals include trace events for userptr invalidation start/complete, successful repin and rebind after CPU invalidation, correct `-EAGAIN` advisory checks, and no lockdep complaints under notifier stress.
