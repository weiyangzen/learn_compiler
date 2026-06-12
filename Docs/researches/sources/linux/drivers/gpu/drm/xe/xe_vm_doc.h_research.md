# Research: sources/linux/drivers/gpu/drm/xe/xe_vm_doc.h

## Purpose
`xe_vm_doc.h` is a kernel-doc narrative for the Xe VM subsystem. It documents user address spaces, VM binds, scratch pages, userptr invalidation, compute mode, fault mode, locking, dma-resv usage, and future work.

## Important APIs/data structures
- The file does not declare C APIs. Its important content is conceptual documentation for VM creation, `DRM_XE_VM_BIND_OP_*` operations, bind queues/engines, userptrs, preempt fences, SVM/fault mode, and dma-resv slots.
- It names key UAPI concepts: VM create flags, VM bind ops, bind syncs, bind engines, immediate binds, fault mode, and user fences.

## Control flow
- VM creation flow: allocate root page table, create default bind engine, optionally populate scratch page defaults, and return a user handle.
- Bind flow: validate input, update page tables by CPU and GPU jobs, attach in/out fences, and optionally bypass GPU updates when immediate CPU updates are possible.
- Munmap-style unbind flow decomposes partial unmaps into full unbinds plus edge rebinds to handle large-page edges safely.
- Compute rebind flow pins userptrs, locks VM and BO reservations, validates evicted BOs, waits/allocates preempt fences, rebinds, waits kernel slots, installs preempt fences, resumes engines, and retries if invalidations raced.
- Fault-mode page fault flow looks up VM/VMA by ASID/address, validates backing store, pins pages or migrates for atomics, rebinds, invalidates TLBs, and responds to GuC.

## Dependencies
- Documents behavior implemented in `xe_vm.c`, userptr/SVM fault code, page-table updates, TLB invalidation, exec queues, GuC communication, and BO eviction.
- References DRM dma-resv usage classes and Xe VM/uAPI flags.

## Integration points
- Serves as subsystem documentation for developers modifying VM bind, userptr, compute mode, multi-GT, fault mode, and locking.
- Connects VM design to `xe_lrc.c`, `xe_guc_ads.c`, page fault workers, access counter handling, and dma-resv ordering.

## Risks
- Documentation can drift from implementation; it mentions some historical or future concepts such as async error handling/restart and TODO links.
- Locking and dma-resv ordering described here is central to correctness; inconsistent implementation can cause deadlocks, page faults, or memory corruption.
- Future platform changes for large sysmem/userptr pages, page-granular BO faults, and optimized fault waits require revisiting this design.

## Test/build signals
- Header is guarded and contains only kernel-doc comments, so build signal is primarily documentation extraction and inclusion success.
- Useful as a review checklist for VM locking, bind sequencing, and dma-resv slot behavior in tests and code review.
