# Research: sources/linux/drivers/gpu/drm/xe/xe_vm.h

## Purpose
`xe_vm.h` is the public internal header for Xe VM management. It exposes VM/VMA lifecycle, ioctl, bind, rebind, invalidation, snapshot, fault, and validation helpers used across the Xe driver.

## Important APIs/data structures
- Declares `MAX_FAULTS_SAVED_PER_VM` and forwards core types such as `xe_vm`, `xe_vma`, `xe_exec_queue`, `xe_sync_entry`, `xe_svm_range`, and `drm_exec`.
- Reference helpers `xe_vm_get()` and `xe_vm_put()` wrap `drm_gpuvm_get/put`.
- VMA accessors include `xe_vma_start()`, `xe_vma_size()`, `xe_vma_end()`, `xe_vma_bo_offset()`, `xe_vma_bo()`, `xe_vma_vm()`, `xe_vma_read_only()`, `xe_vma_userptr()`, `xe_vma_is_null()`, `xe_vma_is_cpu_addr_mirror()`, `xe_vma_has_no_bo()`, and `xe_vma_is_userptr()`.
- VM mode helpers include `xe_vm_has_scratch()`, `xe_vm_in_fault_mode()`, `xe_vm_in_lr_mode()`, `xe_vm_in_preempt_fence_mode()`, and `xe_vm_allow_vm_eviction()`.
- Declares ioctl handlers, bind helpers, rebind helpers, invalidation helpers, protected validation, snapshot capture/print/free, fault capture, and context TLB queue tracking.

## Control flow
- This header does not implement large flows, but it defines invariants used by implementation files: VM closed/banned checks require `vm->lock`, `xe_vm_resv()` returns the DRM GPUVM reservation object, and validation accessors require the VM reservation lock.
- `xe_vm_reactivate_rebind()` queues compute rebind work when preempt-fence mode had deactivated rebinding due to an idle VM.
- `xe_vm_set_validating()`, `xe_vm_clear_validating()`, and `xe_vm_is_validating()` mark the current task during BO validation to avoid self-eviction problems.

## Dependencies
- Includes `xe_assert.h`, `xe_bo_types.h`, `xe_macros.h`, `xe_map.h`, and `xe_vm_types.h`.
- Relies on DRM GPUVM, dma-resv, lockdep, and Xe-specific BO/VM flag layout from `xe_vm_types.h`.

## Integration points
- Included by VM implementation, madvise, page fault/SVM/userptr, exec, BO eviction, TLB invalidation, debug snapshot, and ioctl dispatch code.
- The inline type conversions bridge generic DRM GPUVM/GPUVA operations to Xe-specific `struct xe_vm`, `struct xe_vma`, and `struct xe_vma_op`.

## Risks
- Several helpers are only safe under specific locks; misuse of `xe_vm_is_closed_or_banned()`, validation exec helpers, or mapping validity checks can create races.
- `xe_vm_has_valid_gpu_mapping()` is explicitly advisory and only reliable with external locking in userptr/SVM/BO cases.
- `xe_vma_is_userptr()` depends on the encoded distinction between no-BO, null, and CPU-address-mirror VMAs.

## Test/build signals
- Debug builds enable `vm_dbg` as `drm_dbg`; non-debug builds compile it to a noop.
- Lockdep assertions in inline helpers provide build/runtime validation when proving locking is enabled.
