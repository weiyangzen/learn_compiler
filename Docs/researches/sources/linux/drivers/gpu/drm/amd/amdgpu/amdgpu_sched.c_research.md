# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sched.c

## Purpose
This file implements the AMDGPU scheduler ioctl path for overriding context priorities either for all contexts associated with another DRM file descriptor or for one specific context ID on that file descriptor.

## Important APIs/Data Structures
The exported API is `amdgpu_sched_ioctl`. Local helpers are `amdgpu_sched_process_priority_override` and `amdgpu_sched_context_priority_override`. The code uses `union drm_amdgpu_sched`, `struct amdgpu_fpriv`, `struct amdgpu_ctx_mgr`, `struct amdgpu_ctx`, and context priority helpers.

## Control Flow
The ioctl first validates the operation code and priority. For process-wide override, it resolves the supplied fd to AMDGPU file-private data, locks the context manager, iterates all context handles with `idr_for_each_entry`, and applies the priority override to each context. For context-specific override, it resolves the fd, gets the requested context by ID, applies the override, and drops the context reference.

## Dependencies
The file depends on Linux fd helper macros, PID/file headers, AMDGPU DRM UAPI, AMDGPU core context management, and `amdgpu_vm.h` included through scheduler context dependencies.

## Integration Points
Userspace reaches this through the AMDGPU scheduler ioctl. Context management owns the priority validation and override application. DRM file-private resolution binds an fd from the request to the target process/context set.

## Risks
The ioctl lets one fd name another DRM file descriptor, so fd validation and `amdgpu_file_to_fpriv` are security-critical. Process-wide override holds the context manager lock while iterating every context. Only two operations are accepted; any future UAPI extension must update the validation and dispatch switches together.

## Test/Build Signals
Build signals include matching UAPI operation constants and priority helpers. Runtime signals include `-EINVAL` for invalid fd/op/priority/context ID, successful context priority changes, and correct behavior when multiple contexts exist under one file-private object.
