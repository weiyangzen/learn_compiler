# Research: sources/linux/include/uapi/drm/panthor_drm.h

## Purpose

`panthor_drm.h` defines the DRM userspace ABI for newer Arm Mali GPUs using the Panthor command-stream frontend model. It is a modern, explicitly extensible ABI for device queries, VM creation and binding, BO allocation and mapping, scheduling group creation, queue submission, group state reporting, tiler heaps, BO labeling, user MMIO offset selection, BO cache sync, and BO info query.

## Important APIs and Data Structures

The introductory documentation sets strict extensibility rules: structures are 8-byte aligned, padding is checked as zero, flags can be added but not removed, main structs can grow with zero-compatible fields, indirect objects carry stride/size, and ioctl IDs must only be appended. MMIO offset macros define architecture-sensitive fake mmap offsets for userspace mapping of the flush-id register page.

`enum drm_panthor_ioctl_id` lists all ioctl IDs from `DEV_QUERY` through `BO_QUERY_INFO`, and the final enum defines `DRM_IOCTL_PANTHOR_*` constants through a common `DRM_IOCTL_PANTHOR()` macro. `struct drm_panthor_obj_array` is central to versioned arrays: it carries element stride, count, and user pointer, and `DRM_PANTHOR_OBJ_ARRAY()` initializes it.

Device query structures include `drm_panthor_dev_query`, `drm_panthor_gpu_info`, `drm_panthor_csif_info`, `drm_panthor_timestamp_info`, and `drm_panthor_group_priorities_info`. They expose GPU IDs, feature registers, present masks, coherency, command-stream interface sizes, timestamp/cycle data, and allowed group priorities.

VM management uses `drm_panthor_vm_create`, `vm_destroy`, `vm_bind`, `vm_bind_op`, and `vm_get_state`. Bind operations support map, unmap, and async sync-only operations, with per-operation sync arrays of `drm_panthor_sync_op`. BO management uses `drm_panthor_bo_create`, `bo_mmap_offset`, `bo_set_label`, `bo_sync`, and `bo_query_info`.

Scheduling uses `drm_panthor_queue_create`, `drm_panthor_group_create`, `group_destroy`, `queue_submit`, `group_submit`, and `group_get_state`. A group binds queues to a VM, priority, core masks, and per-job command streams. Tiler memory uses `drm_panthor_tiler_heap_create` and `tiler_heap_destroy`.

## Control Flow

A user-mode driver queries GPU/CSIF/timestamp/priority information, creates a VM, creates BOs, maps BOs into the VM with `VM_BIND`, creates a scheduling group attached to that VM, and submits one or more queue submissions through `GROUP_SUBMIT`. Each queue submission points at a GPU command-stream address and size, carries a latest flush ID for cache-flush reduction, and can wait/signal syncobjs or timeline syncobjs.

VM_BIND can run synchronously or asynchronously. In async mode, per-operation sync arrays are valid, and sync-only operations provide queue ordering without changing mappings. If async binding fails, the VM can become unusable; userspace queries `VM_GET_STATE` and must create a new VM to recover. Tiler heaps are created for render passes needing firmware-managed tiler heap chunks and destroyed by handle. BO sync operations flush or flush-and-invalidate CPU caches for ranges, especially important for imported BOs.

## Dependencies

The header includes `drm.h`, and the object-array macro relies on `uintptr_t` being visible to the including translation unit. The ABI depends on DRM GEM handles, syncobjs and timeline syncobjs, GPU virtual memory, command-stream frontend firmware, Arm Mali coherency modes, tiler heap management, mmap fake offsets, and dma-buf import behavior. It assumes userspace can map a read-only MMIO flush-id page at the documented fake offset.

## Integration Points

Mesa Panthor userspace is the main integration target. Device queries feed compiler limits, queue sizing, coherency choices, and scheduler priority selection. VM_BIND integrates with Vulkan-style explicit VA management. Group and queue submission integrate with command-stream generation and DRM synchronization primitives. User MMIO offset selection supports emulation environments where the host process and guest userspace have different `unsigned long`/pgoff constraints. BO query and sync APIs integrate imported dma-bufs from display, video, camera, or other GPU drivers.

## Risks

The ABI relies heavily on zeroed padding, correct strides, and explicit versioning. Wrong `drm_panthor_obj_array.stride` values can cause the kernel to parse the wrong object layout. VM sizing must leave enough VA range for kernel objects or later allocations can fail. Async VM_BIND failure is sticky at the VM level and requires full VM replacement. Imported BOs are always treated as cached/non-IO-coherent and require `BO_SYNC`; assuming ordinary userland cache maintenance is enough can corrupt data. Group priority levels above medium require privilege. Command stream address and size alignment requirements are strict. The user MMIO offset override is specialized and can break mmap if used incorrectly.

## Test and Build Signals

Build signals include C/C++ inclusion, correct enum ioctl values, and compile coverage of `DRM_PANTHOR_OBJ_ARRAY()` in contexts where `uintptr_t` is available. Runtime tests should cover each device query type with size-probe and data-copy paths, VM create/destroy/bind/get-state, BO create/mmap/query/sync/label, group create/submit/get-state/destroy, tiler heap create/destroy, MMIO flush-id mapping, syncobj and timeline syncobj wait/signal, and imported BO handling. Negative tests should verify nonzero padding rejection, invalid strides, invalid priority without privilege, misaligned command streams, invalid VM range splits, async VM failure state, invalid user MMIO offsets, and BO sync ranges beyond object bounds.
