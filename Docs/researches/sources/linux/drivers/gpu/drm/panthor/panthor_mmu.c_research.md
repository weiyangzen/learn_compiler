# Research: sources/linux/drivers/gpu/drm/panthor/panthor_mmu.c

## Purpose

`panthor_mmu.c` implements Panthor GPU virtual memory management. It owns MMU address-space slot allocation, GPU page-table creation through `io-pgtable`, DRM GPUVA mapping state through `drm_gpuvm`, user and kernel VM creation/destruction, synchronous and scheduled `VM_BIND` execution, MMU fault handling, suspend/resume/reset integration, and debugfs GPUVA reporting.

The file bridges userspace VM bind ioctls and hardware MMU programming. Userspace-visible VM handles are stored in a per-file xarray, while the hardware has a smaller set of AS slots that are assigned lazily and retained through an LRU list until pressure requires eviction.

## Important APIs/Data Structures

- `struct panthor_mmu`: device-level MMU state, including `panthor_irq`, AS slot lock/masks/LRU, VM list, reset flag, and VM bind workqueue.
- `struct panthor_vm`: a DRM GPUVM-backed address space with a DRM scheduler for async bind jobs, `io_pgtable_ops`, root page table, kernel auto-VA `drm_mm`, AS slot state, heap pool pointer, lifecycle flags, fault flags, and locked-region tracking.
- `struct panthor_vma`: Panthor-specific wrapper around `drm_gpuva`, carrying Panthor bind flags.
- `struct panthor_vm_op_ctx`: preallocated per-operation state for map/unmap/remap, including page-table pages, VMA objects, mapped BO state, and target VA range.
- `struct panthor_vm_bind_job`: `drm_sched_job` wrapper for async VM bind operations.
- Public entry points include `panthor_mmu_init()`, `panthor_mmu_unplug()`, reset/suspend/resume hooks, `panthor_vm_create()`, `panthor_vm_pool_create_vm()`, `panthor_vm_bind_job_create()`, `panthor_vm_bind_exec_sync_op()`, `panthor_vm_map_bo_range()`, and `panthor_vm_unmap_range()`.

## Control Flow

Initialization allocates `struct panthor_mmu`, initializes locks/lists, requests the MMU IRQ, creates the VM bind workqueue, and clamps VA bits on 32-bit kernels. `panthor_mmu_pt_cache_init()` creates a 4 KiB kmem cache used by page-table allocation.

VM creation allocates a dummy GEM reservation object, initializes `drm_mm` for kernel VA ranges, creates ARM LPAE stage-1 `io_pgtable_ops` with custom `alloc_pt()`/`free_pt()` hooks, initializes a one-entity DRM scheduler for VM bind jobs, computes Mali `AS_MEMATTR`, inserts the VM in the device VM list, and initializes `drm_gpuvm`.

Mapping and unmapping are split into preparation and execution. Preparation validates ioctl flags/alignment, pins and maps GEM backing storage, creates or obtains `drm_gpuvm_bo`, preallocates VMA objects, and reserves enough page-table pages for worst-case updates. Execution locks `vm->op_lock`, locks the hardware MMU region if the VM has an assigned AS, runs `drm_gpuvm_sm_map()` or `drm_gpuvm_sm_unmap()`, and then flushes/unlocks the region. GPUVA callbacks update page tables and the GPUVA tree.

AS activation uses `panthor_vm_active()`: it takes an existing AS if possible, re-enables a faulty AS after clearing interrupts, finds a free AS, or evicts the least-recently-used idle VM. `panthor_vm_idle()` drops an active reference and moves the VM to the AS LRU instead of immediately disabling it.

MMU faults are handled by `panthor_mmu_irq_handler()`. It decodes fault status/address, marks the AS faulty, marks the VM with `unhandled_fault`, clears the interrupt, disables the AS to stop jobs, and reports the event to the scheduler with `panthor_sched_report_mmu_fault()`.

## Dependencies

This file depends heavily on DRM GPUVM, DRM scheduler, DMA reservation objects, GEM shmem helpers, Linux xarray, `drm_mm`, `io-pgtable` ARM LPAE support, runtime PM, Panthor GPU cache flushing, Panthor heap management, Panthor device reset scheduling, Panthor GEM objects, Panthor register definitions, and Panthor IRQ wrapper macros.

## Integration Points

- Scheduler integration: VM faults wake scheduler processing; VM destruction flushes scheduler ticks when active; job submission uses `panthor_vm_prepare_mapped_bos_resvs()` and `panthor_vm_update_resvs()`.
- GEM integration: VM maps Panthor GEM objects, respects exclusive VM root GEM restrictions, pins shmem pages, and links GPUVA mappings to `drm_gpuvm_bo`.
- Heap integration: per-VM tiler heap pools are created lazily and destroyed with VM teardown.
- Reset/PM integration: suspend/unplug disable AS slots and IRQs; pre-reset stops VM bind schedulers; post-reset clears AS state and restarts bind schedulers.
- Debugfs integration: when enabled, `panthor_mmu_debugfs_init()` exposes GPUVA information for all VMs.

## Risks

The main correctness risks are lock ordering across `vm->op_lock`, MMU AS slot lock, GPUVM locks, and DMA reservation locks; failure paths in async VM bind can leave VM/page-table state inconsistent, so the code marks VMs unusable; partial huge-page unmaps require wider hardware locks and remaps; AS slot reuse must avoid stale TLB/cache state; and fault handling disables hardware AS state while higher-level scheduler state must catch up. The code also relies on preallocation because bind execution can happen in signaling-sensitive paths.

## Test/Build Signals

Useful build signals are successful compilation with `CONFIG_DRM_PANTHOR`, `CONFIG_DEBUG_FS`, `CONFIG_PM`, and 32-bit compile coverage for VA-bit clamping. Runtime signals include VM create/destroy ioctl tests, map/unmap/remap coverage including huge-page-backed BOs, async VM bind fence completion/error propagation, GPU page-fault injection, reset during VM bind, suspend/resume with active VMs, and debugfs `gpuvas` output.
