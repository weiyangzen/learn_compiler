# Research: sources/linux/include/uapi/linux/kfd_ioctl.h

## Purpose
`kfd_ioctl.h` defines the AMD Kernel Fusion Driver UAPI for GPU compute processes. It covers queue management, memory allocation and mapping, events, SMI telemetry events, SVM attributes, XNACK mode, CRIU checkpoint/restore, runtime debugging, and debugger trap operations.

## Important APIs/Data Structures
Versioning is exposed through `KFD_IOCTL_MAJOR_VERSION` and `KFD_IOCTL_MINOR_VERSION`. Queue structures include create, destroy, update, CU mask, and wave-state arguments. Memory APIs include allocation/free/map/unmap, dmabuf import/export, available memory, memory policy, SVM attributes, and XNACK mode. Event APIs include create/destroy/set/reset/wait and exception payloads. Debug structures cover runtime enable, queue/device snapshots, trap operation arguments, exception masks, wave launch controls, queue suspend/resume, address watch, and exception queries. Ioctls are rooted at `AMDKFD_IOCTL_BASE`.

## Control Flow
A compute runtime queries version, obtains process apertures, creates queues, allocates and maps memory to GPUs, submits work through queue rings, and handles events or memory exceptions. SVM flows set/query address-range attributes and may enable XNACK before queues exist. Debug flows enable runtime coordination, attach a debugger to a target PID, configure exceptions/traps, suspend queues, inspect snapshots, and resume execution. CRIU flows use process-info, checkpoint, unpause, restore, and resume operations.

## Dependencies
The header includes `<drm/drm.h>` and `<linux/ioctl.h>`. It uses DRM/KFD file descriptors, dmabuf FDs, GPU IDs, user pointers represented as `__u64`, and ioctl direction macros.

## Integration Points
It integrates with ROCr/HSA runtimes, AMDGPU DRM render nodes, dmabuf sharing, SMI monitoring tools, CRIU, debuggers, GPU memory managers, and profiling or telemetry consumers.

## Risks
The ABI is broad and versioned; callers must use the minor version to know which fields are valid. Queue and memory operations are stateful and GPU-ID specific. SVM/XNACK mode must be selected before queues exist. Debug operations are permission and ptrace sensitive, and some require runtime enablement or hardware scheduling support. Flexible SVM attributes and array pointers need careful size validation.

## Test/Build Signals
Build tests should compile all ioctl payloads and command numbers. Runtime signals include version query, process aperture query, queue create/destroy on supported GPUs, memory alloc/map/unmap/free round trips, event wait timeout behavior, SMI fd polling, SVM attribute get/set, expected XNACK restrictions with active queues, and debugger ioctl permission checks.
