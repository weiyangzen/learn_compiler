# Research: sources/linux/drivers/gpu/drm/xe/xe_exec_queue.c

## Purpose
`xe_exec_queue.c` implements creation, lookup, property management, destruction, fence tracking, run-time accounting, and multi-queue grouping for Xe execution queues. It abstracts over GuC and execlist submission backends via `xe_exec_queue_ops`.

## Important APIs/data structures
Public APIs include `xe_exec_queue_create()`, `xe_exec_queue_create_class()`, `xe_exec_queue_create_bind()`, `xe_exec_queue_destroy()`, `xe_exec_queue_fini()`, lookup/get/put helpers through the header, queue create/destroy/get/set-property IOCTLs, LR/idle/kill helpers, last-fence and TLB-invalidation fence helpers, run-tick update, and LRC/HWSP rebase. Internal structures include multi-queue groups, dependency schedulers, user-extension parsers, and queue property setter tables.

## Control flow
Allocation initializes queue identity, backend pointers, ring ops, scheduling defaults, locks/lists, optional dependency schedulers, VM refs, and user extensions. Initialization calls backend `init()` before creating LRCs to satisfy VF migration fixups, creates all LRCs, then optionally adds PXP tracking. User create IOCTL validates engine placements, VM state, multi-LRC support, SR-IOV scheduling constraints, bind-queue special cases, and multi-queue group properties. User ID allocation is deliberately last to avoid exposing half-created queues. Destroy IOCTL erases the xarray ID, increments `pending_removal`, removes hardware-engine-group membership, kills backend execution, and drops the queue ref. Finalization updates run ticks, wakes fdinfo waiters, releases LRCs, VM/file refs, PXP, dependency schedulers, multi-queue group resources, and fences.

## Dependencies
The file depends on DRM device/file/syncobj, UAPI queue structs, Xe BO, dependency scheduler, device/GT/SR-IOV helpers, hw-engine groups, IRQ, LRC, migration, runtime PM, tracing, VM, and PXP.

## Integration points
Exec submission looks up queues and uses their VM/backend/ring state. VM bind uses special bind queues tied to migrate VMs. fdinfo depends on `pending_removal` and run-tick updates. GuC/execlist backends supply queue ops.

## Risks
Queue lifetime is refcounted and exposed to userspace; ordering mistakes can cause UAF. Multi-queue groups retain secondary LRC refs until group destruction. Last-fence helpers require strict lock contexts. Parallel queues require contiguous logical masks. PXP queues must not be listed until fully initialized.

## Test/build signals
Runtime signals include queue IOCTL success/failure, xarray ID assignment, `-EINVAL` for invalid placements/properties, `-EOPNOTSUPP` for unsupported multi-LRC, fdinfo run-tick updates, and backend destroy/fini paths. `ALLOW_ERROR_INJECTION` covers create paths.
