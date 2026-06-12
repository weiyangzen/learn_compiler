# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_reset.h

## Purpose
This header declares AMDGPU reset control, reset contexts, reset handlers, reset domains, reset source/flag enums, and helper APIs used by GPU recovery and ASIC-specific reset code.

## Important APIs/Data Structures
`enum AMDGPU_RESET_FLAGS` defines reset behavior bits such as full reset, skipping HW reset, skipping coredump, and host FLR. `enum AMDGPU_RESET_SRCS` identifies reset causes. `struct amdgpu_reset_context` carries method, requesting device, guilty job, hive, reset device list, flags, and source. `struct amdgpu_reset_handler` models phase callbacks. `struct amdgpu_reset_control` owns handler arrays, reset work, mutex, active method, and async dispatch. `struct amdgpu_reset_domain` provides refcounting, workqueue, type, semaphore, and reset status atomics.

## Control Flow
The header provides inline refcount helpers for reset domains, an inline work scheduler, an inline pending check that requires the domain semaphore to be held, and DPC status setters/getters that also toggle `adev->no_hw_access`. The non-inline functions are implemented in reset code and ASIC modules.

## Dependencies
It includes `amdgpu.h`, so it depends on AMDGPU core device, job, hive, reset method, workqueue, mutex, kref, list, atomic, and semaphore definitions.

## Integration Points
GPU recovery code builds `amdgpu_reset_context` values and routes them through `amdgpu_reset_control` handlers. Register access and other hardware paths observe `adev->no_hw_access` and reset-domain semaphores. XGMI hive reset and single-device reset use the domain type and workqueue scheduling helpers.

## Risks
The handler ABI permits optional phase callbacks, but generic callers must not call NULL callbacks. Reset-domain lifetime depends on callers balancing get/put operations. `amdgpu_reset_pending` requires lock discipline and asserts the semaphore is held. DPC status directly suppresses hardware access, so incorrect status transitions can block register operations.

## Test/Build Signals
Build coverage comes from all reset users compiling against the enums and structures. Runtime signals include reset work scheduling, DPC status behavior, reset-domain refcount release, reset source descriptions, and ASIC reset handlers conforming to this interface.
