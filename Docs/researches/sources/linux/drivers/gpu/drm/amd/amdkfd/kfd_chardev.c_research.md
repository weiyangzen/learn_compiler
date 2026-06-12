# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c

## Purpose

`kfd_chardev.c` implements the `/dev/kfd` character device, which is the primary userspace ABI for AMD KFD/HSA process, queue, memory, event, SVM, CRIU, runtime, and debugger operations. It registers the device node, creates and releases `kfd_process` contexts on open/close, dispatches KFD ioctls through a table of UAPI command descriptors, and handles special KFD `mmap` offsets for doorbells, events, reserved memory, and MMIO remap pages.

## Important APIs/Data Structures

- `kfd_chardev_init()` and `kfd_chardev_exit()` register/unregister the character major, class, and `kfd` device.
- `kfd_open()` rejects nonzero minors and 32-bit callers, creates a `kfd_process`, initializes CWSR APU state, and stores the process in `file->private_data`.
- `kfd_release()` drops the file-owned process reference and notifies non-primary process contexts.
- `struct file_operations kfd_fops` wires `.open`, `.release`, `.unlocked_ioctl`, `.compat_ioctl`, and `.mmap`.
- `struct amdkfd_ioctl_desc amdkfd_ioctls[]` maps UAPI ioctl numbers to handlers, optional validators, flags, and names.
- Queue APIs include `kfd_ioctl_create_queue`, `kfd_ioctl_destroy_queue`, `kfd_ioctl_update_queue`, `kfd_ioctl_set_cu_mask`, `kfd_ioctl_get_queue_wave_state`, and `kfd_ioctl_alloc_queue_gws`.
- Memory APIs include `kfd_ioctl_alloc_memory_of_gpu`, `kfd_ioctl_free_memory_of_gpu`, `kfd_ioctl_map_memory_to_gpu`, `kfd_ioctl_unmap_memory_from_gpu`, `kfd_ioctl_get_available_memory`, dmabuf import/export/info, and `kfd_dev_is_large_bar`.
- Event/runtime/debug APIs include KFD event create/destroy/set/reset/wait, SMI event opening, `kfd_ioctl_runtime_enable`, and `kfd_ioctl_set_debug_trap`.
- CRIU support is grouped under `kfd_ioctl_criu()` and helpers for process/device/BO/object checkpoint, restore, unpause, and resume.
- `kfd_mmap()` decodes `KFD_MMAP_TYPE_*` and `KFD_MMAP_GPU_ID()` from `vm_pgoff`.

## Control Flow

Initialization calls `register_chrdev`, `class_register`, and `device_create`; teardown reverses those steps. Opening `/dev/kfd` validates the minor and userspace mode, creates a process object, performs per-process initialization, and gives the file descriptor ownership of that process reference. Releasing the file drops that reference.

Ioctl dispatch starts in `kfd_ioctl()`: it validates the ioctl number range, normalizes userspace command sizes to the kernel descriptor, checks that the FD is being used by the owning thread-group leader unless checkpoint/restore is ptrace-attached, enforces `CAP_CHECKPOINT_RESTORE` or `CAP_SYS_ADMIN` for CRIU operations, copies arguments into a stack or heap buffer, runs optional validation, invokes the handler, and copies output back for output ioctls.

Queue creation converts user arguments into `queue_properties`, locks the process, resolves/binds the target GPU process-device data, allocates process doorbells and user queue buffers as needed, creates the queue through the process queue manager, returns the queue id and doorbell mmap offset, unlocks, and raises a debug queue-new event. Update/destroy/CU-mask/wave-state paths are narrower wrappers around PQM operations under the process mutex.

Memory allocation validates size and SVM conflicts, binds the process to the GPU, handles special doorbell/MMIO offsets, calls GPUVM allocation, records an IDR handle in the PDD, updates VRAM accounting, and returns a combined GPU/id handle. Mapping and unmapping copy a user device-id array, translate the handle to a `kgd_mem`, bind peers, call GPUVM map/unmap, synchronize page-table updates, flush TLBs, and maintain `n_success`.

CRIU flow has explicit phases: `PROCESS_INFO` evicts queues and reports object counts/private-data size; `CHECKPOINT` serializes process, devices, queues/events/SVM, and BOs; `RESTORE` evicts queues, restores process/device state, restores BOs and objects, and checks private-data consumption; `UNPAUSE` restores queues; `RESUME` resumes SVM/MMU notifications for the target process.

Runtime/debug trap ioctls resolve and authorize a target PID, enforce ptrace and primary-context constraints, lock the target process, check runtime state restrictions, and dispatch suboperations into `kfd_debug.c`, PQM snapshots, queue suspend/resume, and runtime event delivery.

## Dependencies

This file depends on Linux character-device, file, mmap, capability, ptrace, uaccess, dma-buf, time, and memory-management APIs. Internally it integrates with `kfd_priv.h`, the process queue manager, device queue manager, SVM, SMI events, debug traps, doorbells, event handling, topology enumeration, process/device binding, and amdgpu KGD/GPUVM/dmabuf hooks.

## Integration Points

- User mode interacts through `/dev/kfd` ioctls defined in `uapi/linux/kfd_ioctl.h`.
- Process lifetime and per-GPU state are owned through `struct kfd_process` and `struct kfd_process_device`.
- Queue operations flow into PQM/DQM and may trigger debugger-visible events.
- GPU memory and dmabuf operations bridge to amdgpu GPUVM and DRM file descriptors.
- SVM and XNACK ioctls are conditional on `CONFIG_HSA_AMD_SVM`.
- CRIU ioctls depend on queue/event/SVM checkpoint helpers and CAP-gated restore semantics.
- `mmap` offsets connect user mappings to doorbell, event, reserved-memory, and MMIO handlers.

## Risks

- This is a large ABI boundary: argument size handling, copy-to/from-user behavior, and ioctl numbering must remain compatible with userspace.
- Many paths rely on `p->mutex`, `event_mutex`, IDR handles, and process ownership checks; lock ordering or missed cleanup can leak BOs, dmabufs, doorbells, or process references.
- Memory mapping/unmapping is partially resumable through `n_success`; incorrect error propagation can leave inconsistent peer mappings.
- SVM conflict checks, USERPTR restrictions, and MMU-notification blocking are sensitive to address ranges and process context type.
- CRIU paths serialize private driver state and file descriptors; failures after dmabuf export are explicitly managed by `commit_files`.
- Debug/runtime operations interact with ptrace, queue state, runtime semaphores, and hardware debug registers, so partial activation must unwind cleanly.

## Test/Build Signals

- Build coverage should include `CONFIG_HSA_AMD_SVM` enabled and disabled because XNACK/SVM handlers compile different bodies.
- UAPI smoke tests should open `/dev/kfd`, call `GET_VERSION`, query apertures, create/destroy events, and validate expected rejection from 32-bit or wrong-process FD use.
- Queue tests should cover create/update/destroy, CU mask validation, SDMA engine-id validation, and debug queue-new event reporting.
- GPUVM tests should cover alloc/free, map/unmap to multiple devices with `n_success`, dmabuf import/export/info, doorbell and MMIO remap mmap offsets, and large-BAR/public VRAM restrictions.
- CRIU tests should exercise process-info, checkpoint, restore, unpause, and resume with queues, events, BOs, and SVM ranges.
- Debug tests should cover ptrace authorization, runtime enable/disable, trap enable/disable, queue/device snapshots, address watch, and exception query behavior.
