# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_svm.c

## Purpose
`nouveau_svm.c` implements Nouveau shared virtual memory: client SVM VMM creation, MMU notifier invalidation, HMM-based GPU page fault handling, device-private migration binding, and GPU fault replay/cancel.

## Important APIs/Data Structures
`struct nouveau_svm` owns global SVM state, an instance-to-SVMM list, and fault buffers. Each fault buffer tracks NVIF object/event state, get/put pointers, cached `nouveau_svm_fault` entries, and work item. `struct nouveau_ivmm` maps a channel instance pointer to `struct nouveau_svmm`. Exported APIs include `nouveau_svmm_init/fini/join/part/bind/invalidate()`, PFN helpers, and global init/fini/suspend/resume.

## Control Flow
Client init creates a managed, replayable-fault VMM and registers an MMU notifier for the current process, rejecting duplicate SVM setup. Channel join/part updates the global instance map. CPU invalidation callbacks clear GPU PFNs except for migration-owned device-private invalidations and unmanaged-range exceptions. Fault events schedule work, cache hardware fault entries, sort them by instance/address/access, resolve each instance to an SVMM, use HMM or device-exclusive handling to fault/map CPU pages or atomics, send `NVIF_VMM_V0_PFNMAP`, cancel unhandled faults, then replay handled faults. Bind ioctl currently supports best-effort migration of a VA range to GPU VRAM only.

## Dependencies
It depends on NVIF VMM/object/event/classes, Nouveau channel and dmem migration helpers, Linux HMM, MMU interval notifiers, memremap/device-private pages, rmap/device-exclusive APIs, sorting, and process `mm` locking.

## Integration Points
SVM ties GPU channels to process address spaces, dmem migration, GPUVM/VMM PFN mapping, and NVIF fault-buffer events. Other Nouveau memory code can use `nouveau_pfns_alloc/map/free()` to program SVM PFN arrays.

## Risks
Fault handling is concurrency-sensitive: MMU interval notifier sequence checks, `svmm->mutex`, and process `mm` references must align to avoid stale mappings. Atomics use device-exclusive pages and can fail with `-EINVAL`/`-EBUSY`. The file disables SVM on Volta+ because channel recovery is not fixed. The bind ioctl is intentionally limited and ignores per-page migration errors.

## Test/Build Signals
Runtime signals include successful SVM init ioctl, channel join mapping faults to the right SVMM, CPU invalidations clearing GPU mappings, replayable faults being serviced and replayed, fault cancel on invalid instances, and suspend/resume blocking/re-enabling fault events.
