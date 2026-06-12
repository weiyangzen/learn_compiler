# Research: sources/linux/include/uapi/drm/xe_drm.h

## Purpose
`xe_drm.h` defines the userspace ABI for Intel Xe DRM devices. It exposes the ioctl numbers, extensible request structures, query records, memory objects, VM binding operations, execution queues, synchronization primitives, observation/performance interfaces, memory advice, protected-content state, and RAS naming constants used by Mesa, compute runtimes, and diagnostic tools.

## Important APIs/Data Structures
The central API surface is the `DRM_IOCTL_XE_*` ioctl set: device query, GEM create and mmap offset, VM create/destroy/bind/get-property, exec queue create/destroy/get/set-property, exec submission, user-fence wait, observation, madvise, and memory range attribute query. Important structures include `drm_xe_device_query`, `drm_xe_gem_create`, `drm_xe_vm_create`, `drm_xe_vm_bind`, `drm_xe_exec_queue_create`, `drm_xe_exec`, `drm_xe_sync`, `drm_xe_wait_user_fence`, and the OA/EU stall query and stream records. The header uses `drm_xe_user_extension` and `drm_xe_ext_set_property` for extensible property chains.

## Control Flow
Typical userspace flow is query capabilities, create GEM buffers, create a VM, bind memory into the VM, create execution queues for selected engine classes, submit batches with sync objects or user fences, wait for completion, then destroy queues, unbind memory, and destroy the VM. Query commands use a two-phase length/pointer pattern for variable-size records such as engines, memory regions, GTs, topology masks, OA units, and firmware versions.

## Dependencies
This header depends on `drm.h` for DRM ioctl encoding and base structures. It also relies on fixed-width UAPI integer types and DRM sync object semantics supplied elsewhere in the DRM UAPI.

## Integration Points
The ABI is consumed by libdrm, Mesa, media and compute stacks, performance tooling, and conformance tests. Kernel integration is through the Xe DRM driver's ioctl dispatch and GEM/VM/engine subsystems.

## Risks
ABI compatibility is the main risk: structure padding, reserved fields, extension-chain semantics, and flag validation must remain stable. VM bind and userptr operations expose address, lifetime, and synchronization hazards. Performance/OA and protected-content interfaces can leak privileged hardware state if capability checks are incomplete.

## Test/Build Signals
Useful signals are successful UAPI header compilation, ioctl number stability checks, libdrm/Mesa build coverage, IGT Xe tests for query, GEM, VM bind, exec, sync, OA, madvise, and fault paths, plus 32-bit userspace compatibility tests for pointer-sized fields.
