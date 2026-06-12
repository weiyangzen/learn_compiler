# Research: sources/linux/drivers/gpu/drm/panthor/panthor_mmu.h

## Purpose

`panthor_mmu.h` declares the Panthor MMU and VM management interface used by the rest of the driver. It exposes device-level MMU lifecycle hooks, VM mapping APIs, VM pool management, bind job helpers, reservation-object helpers, heap accounting helpers, page-table cache lifecycle, and optional debugfs initialization.

## Important APIs/Data Structures

The header forward-declares `struct panthor_mmu`, `struct panthor_vm`, `struct panthor_vma`, `struct panthor_heap_pool`, `struct panthor_gem_object`, `struct drm_exec`, `struct drm_sched_job`, and `struct drm_memory_stats`.

Important function groups:

- Device lifecycle: `panthor_mmu_init()`, `panthor_mmu_unplug()`, `panthor_mmu_pre_reset()`, `panthor_mmu_post_reset()`, `panthor_mmu_suspend()`, `panthor_mmu_resume()`.
- Direct VM operations: `panthor_vm_map_bo_range()`, `panthor_vm_unmap_range()`, `panthor_vm_get_bo_for_va()`.
- AS state: `panthor_vm_active()`, `panthor_vm_idle()`, `panthor_vm_page_size()`, `panthor_vm_as()`.
- VM lifecycle and pools: `panthor_vm_create()`, `panthor_vm_get()`, `panthor_vm_put()`, `panthor_vm_pool_create()`, `panthor_vm_pool_destroy()`, `panthor_vm_pool_create_vm()`, `panthor_vm_pool_destroy_vm()`, `panthor_vm_pool_get_vm()`.
- Bind job path: `panthor_vm_bind_exec_sync_op()`, `panthor_vm_bind_job_create()`, `panthor_vm_bind_job_prepare_resvs()`, `panthor_vm_bind_job_update_resvs()`, `panthor_vm_bind_job_put()`.
- Reservation helpers: `panthor_vm_prepare_mapped_bos_resvs()`, `panthor_vm_add_bos_resvs_deps_to_job()`, `panthor_vm_add_job_fence_to_bos_resvs()`, `panthor_vm_update_resvs()`.
- Fault state: `panthor_vm_has_unhandled_faults()`, `panthor_vm_is_unusable()`.

`PANTHOR_VM_KERNEL_AUTO_VA` is a sentinel VA value used to request allocation from the kernel auto-VA range.

## Control Flow

Callers initialize MMU state early with `panthor_mmu_init()` and module-level page-table cache state with `panthor_mmu_pt_cache_init()`. Per-file open paths create a VM pool, ioctl handlers create/destroy/get VMs through the pool APIs, and job submission paths use the reservation helpers before scheduling jobs. During execution, scheduler code calls `panthor_vm_active()` before binding a group to hardware and `panthor_vm_idle()` after unbinding. Reset and PM paths call the corresponding MMU hooks to stop queues, clear AS state, and resume interrupts.

## Dependencies

The header depends on Linux DMA reservation declarations and DRM scheduler/exec types. It assumes core Panthor types are available through including translation units, especially `panthor_device`, `panthor_file`, and UAPI structs from `drm/panthor_drm.h`.

## Integration Points

The interface is consumed by scheduler, firmware, heap, GEM, ioctl, fdinfo, reset, PM, and debugfs code. It is the boundary between GPU virtual address management and command scheduling.

## Risks

Because this header exposes opaque VM pointers and both synchronous and asynchronous bind paths, caller-side reference ownership and reservation-lock ordering are critical. APIs returning VM or BO references require matching puts, and AS activation/idle must be paired by scheduler code to avoid leaked active counts or premature AS reuse.

## Test/Build Signals

Build signals include all Panthor translation units compiling against the declarations and debugfs builds seeing `panthor_mmu_debugfs_init()`. Runtime signals include VM pool handle lifecycle tests, bind-job reservation preparation, scheduler AS activation/idle pairing, and fault-state queries after injected MMU faults.
