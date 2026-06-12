# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_svm.c

## Purpose

This file implements AMD KFD shared virtual memory range management. It tracks per-process virtual address ranges shared with GPUs, applies SVM ioctl attributes, migrates pages between system memory and VRAM, maps pages into GPU page tables, handles GPU retry page faults, responds to CPU MMU invalidations, coordinates queue eviction/restore, manages SVM BO lifetime, and checkpoints/restores SVM metadata for CRIU.

## Important APIs and Data Structures

- `struct svm_range` is the central range object, defined in `kfd_svm.h`; this file manages its interval-tree membership, notifier, DMA mappings, attributes, child splits, SVM BO, and validation state.
- `struct svm_range_bo` tracks the backing VRAM BO, eviction fence, work items, reference count, owning node, and list of ranges sharing that BO.
- `struct svm_validate_context` collects process, range, target GPU bitmap, and `drm_exec` state while reserving page tables and validating mappings.
- Public entry points include `svm_range_list_init()`, `svm_range_list_fini()`, `svm_ioctl()`, `svm_range_restore_pages()`, `svm_range_from_addr()`, `svm_range_vram_node_new()`, `svm_range_vram_node_free()`, `svm_range_schedule_evict_svm_bo()`, CRIU helpers, and XNACK reserve switching.
- `svm_range_mn_ops` registers `svm_range_cpu_invalidate_pagetables()` as the MMU interval notifier invalidation callback.

## Control Flow

Range creation starts from `svm_ioctl()`, which page-shifts the user address and dispatches set/get attribute requests. `svm_range_set_attr()` validates attributes, flushes deferred work, checks VM validity, transactionally splits or clones overlapping ranges with `svm_range_add()`, applies attributes, updates interval-tree and MMU notifier state, then triggers migration and GPU mapping when needed. `svm_range_get_attr()` reads overlapping ranges and folds attributes across the requested interval.

Validation and mapping flow through `svm_range_validate_and_map()`: choose target GPUs based on requested GPU, XNACK mode, access bitmaps, actual location, and always-mapped state; reserve page-table BOs with `drm_exec`; obtain pages with HMM for system memory; DMA-map pages for target devices; check notifier validity and child splits under the range lock; update GPU page tables; then release reservations and update the validation timestamp.

CPU invalidation reaches `svm_range_cpu_invalidate_pagetables()`. Depending on XNACK and always-mapped state, `svm_range_evict()` either marks ranges invalid, quiesces process queues, and schedules delayed restore work, or directly unmaps affected GPU mappings. `svm_range_restore_work()` later revalidates invalid ranges and resumes queues.

GPU retry faults enter `svm_range_restore_pages()`. It finds or creates a suitable range, chooses the best restore location, migrates to VRAM or system memory when necessary, and validates/maps the faulting address range. TTM eviction of SVM BOs is handled by `svm_range_schedule_evict_svm_bo()` and `svm_range_evict_svm_bo_worker()`, which migrate VRAM pages back to system memory before signaling the eviction fence.

CRIU flow is split into metadata sizing, checkpoint copyout, restore copyin, and resume. Checkpoint queries SVM attributes per range and writes `kfd_criu_svm_range_priv_data`; restore stores copied metadata; resume rebuilds SVM attributes and ranges through `svm_range_set_attr()`.

## Dependencies

The file depends on Linux MM, HMM, MMU interval notifier, DMA mapping, workqueue, interval tree, mutex, kref, and user-copy facilities. AMDGPU dependencies include VM update/validation, BO allocation and placement, HMM helpers, XGMI/hive checks, reset-domain state, fences, TTM resources, and migration helpers from `kfd_migrate.h`. KFD dependencies include process-device lookup, queue quiesce/resume, SMI event emission, KFD ioctl SVM attributes, and XNACK process state.

## Integration Points

The ioctl layer calls `svm_ioctl()`. Interrupt/fault handling calls `svm_range_restore_pages()` for GPU page faults. Migration helpers call back into SVM for VRAM node allocation, DMA unmap, and range state changes. Queue management is integrated through `kgd2kfd_quiesce_mm()` and `kgd2kfd_resume_mm()`. SMI observability is integrated through page fault, migration, queue restore, and unmap events. CRIU code calls the checkpoint, restore, resume, and sizing functions. Process setup/teardown calls range-list init/fini.

## Risks

This file is highly concurrency-sensitive. Correctness depends on ordering between `svms->lock`, `mmap_lock`, `process_info->lock`, `prange->migrate_mutex`, range locks, notifier invalidation, and workqueue flushing. Partial migration or mapping failures after attribute transactions can leave partially applied state by design. DMA address arrays must distinguish normal DMA mappings from VRAM-domain encoded addresses. XNACK-on and XNACK-off behavior diverge substantially. Range splitting and deferred list work carry use-after-free risk if list and mmap locking rules are violated.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_HSA_AMD_SVM`, HMM, TTM, DRM exec, and AMDGPU migration APIs. Runtime signals include SVM set/get attr ioctl behavior, GPU retry fault recovery, CPU `munmap`/mprotect invalidation behavior, migration to and from VRAM, queue eviction and restore, no DMA mapping leaks, SVM BO eviction fence completion, CRIU checkpoint/restore metadata round trips, and XNACK switching with expected reserved memory accounting.
