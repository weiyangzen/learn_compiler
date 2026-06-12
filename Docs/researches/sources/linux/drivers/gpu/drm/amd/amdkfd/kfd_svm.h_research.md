# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_svm.h

## Purpose

This header defines the KFD SVM range data model and the callable SVM API. It also provides no-op or error stubs when `CONFIG_HSA_AMD_SVM` is disabled, allowing other KFD code to compile without full SVM support.

## Important APIs and Data Structures

- `SVM_RANGE_VRAM_DOMAIN` marks encoded DMA addresses that refer to VRAM rather than normal DMA mappings.
- `SVM_ADEV_PGMAP_OWNER(adev)` chooses a page-map owner using the XGMI hive when present.
- `struct svm_range_bo` owns an SVM VRAM BO, eviction fence/work, release work, range list, refcount, and node pointer.
- `enum svm_work_list_ops` and `struct svm_work_list_item` describe deferred range-list operations such as unmap, add, notifier update, and map.
- `struct svm_range` stores range bounds, interval-tree node, list nodes, DMA addresses per GPU, TTM resource, SVM BO, attributes, access bitmaps, notifier, deferred work state, child splits, mapped state, and queue refcount.
- Function prototypes cover lifecycle, ioctl handling, lookup, VRAM allocation/free, fault restore, eviction, deferred work, DMA unmap, CRIU, node/process-device lookup, range-list flushing, max-page sizing, and XNACK reserve switching.

## Control Flow

When SVM is enabled, callers initialize a process range list, create or modify ranges through `svm_ioctl()`, find ranges with `svm_range_from_addr()`, restore pages on GPU faults, and tear down ranges at process exit. Inline `svm_range_lock()` saves `PF_MEMALLOC` state with `memalloc_noreclaim_save()` before taking the range mutex and restores it on unlock. When SVM is disabled, init/fini become no-ops, restore returns `-EFAULT`, eviction scheduling warns and returns `-EINVAL`, CRIU restore returns `-EINVAL`, and support checks are false.

## Dependencies

The enabled path includes Linux rwsem/list/mutex/sched-mm support plus AMDGPU and KFD private headers. It depends on constants such as `MAX_GPU_INSTANCE`, KFD ioctl SVM flags and attributes, `struct svm_range_list`, process/device types, MMU interval notifiers, and TTM/AMDGPU types referenced through pointers.

## Integration Points

KFD process management embeds and initializes `struct svm_range_list` and calls this API for lifecycle. Fault handlers use `svm_range_restore_pages()`. Migration and eviction code use VRAM and BO helpers. CRIU support uses the checkpoint/restore/resume prototypes. Topology code uses `KFD_IS_SVM_API_SUPPORTED()` to advertise SVM capability.

## Risks

Consumers must respect the locking expectations implemented in `kfd_svm.c`; the header exposes structures directly, so incorrect external manipulation can violate interval-tree, notifier, or BO lifetime invariants. The disabled stubs intentionally do not emulate full behavior, so callers must tolerate negative errors and false capability checks.

## Test and Build Signals

Build both enabled and disabled SVM configurations. Enabled builds should type-check all prototypes against `kfd_svm.c`; disabled builds should verify callers compile against stubs. Runtime signals include successful SVM process init/fini, ioctl set/get attr, fault restore, eviction scheduling, CRIU metadata sizing, and correct topology capability updates through `KFD_IS_SVM_API_SUPPORTED()`.
