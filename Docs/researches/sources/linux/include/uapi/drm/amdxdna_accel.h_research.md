# Research: sources/linux/include/uapi/drm/amdxdna_accel.h

## Purpose
This header defines the DRM accelerator UAPI for AMD XDNA/NPU devices. It exposes ioctls and structures for hardware contexts, buffer objects, command execution, device telemetry, AIE metadata, power modes, and array-style queries.

## Important APIs and Data Structures
The ioctl IDs include create/destroy/configure hardware context, create/query/sync BO, execute command, get info, set state, and get array. Core structs include `amdxdna_drm_create_hwctx`, `amdxdna_drm_config_hwctx`, `amdxdna_drm_create_bo`, `amdxdna_drm_get_bo_info`, `amdxdna_drm_sync_bo`, and `amdxdna_drm_exec_cmd`.

Query structures cover AIE status, AIE version and metadata, clocks, sensors, hardware contexts, firmware version, resource info, telemetry headers, power mode, async errors, and BO usage. Enums define device type, BO type, command type, hardware-context config parameter, get/set parameters, sensor type, and power mode. Invalid handle/address macros use all-ones or zero sentinels depending on object type.

## Control Flow
Userspace typically creates BOs, creates a hardware context with QoS hints and queue/log buffers, configures compute units or debug buffers, submits execution commands with command and argument arrays, synchronizes BOs, queries info, and destroys the context. Query ioctls use a param selector plus buffer pointer/size, while array queries report element size and count in/out.

## Dependencies
The header includes `linux/stddef.h` and `drm.h`. It relies on DRM ioctl encoding, fixed-width UAPI typedefs, flexible array annotations such as `__counted_by`, and C++ `extern "C"` guards.

## Integration Points
It integrates with the AMD XDNA DRM/accelerator driver, userspace NPU runtimes, command submission queues, firmware telemetry, AIE resource management, DMA buffer sharing, and DRM sync primitives returned by context creation.

## Risks
Many fields are marked MBZ and must be zero for forward compatibility. Pointer fields are encoded as `__u64` and need compat-safe validation. Variable-size arrays and parameter buffers require strict size checking, especially the documented 4 KiB limit for pointer-based hardware-context config. QoS, power, preemption, and debug state controls may require privilege or device support that userspace must query.

## Test and Build Signals
Signals include UAPI and userspace runtime builds, ioctl size checks, context lifecycle tests, BO mmap/sync tests, command submission tests, telemetry/query tests, power/preemption state tests, and compat builds for 32-bit userspace pointers.
