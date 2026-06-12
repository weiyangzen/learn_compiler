# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_sys.c

## Purpose

This file implements the AMDGPU system callback table consumed by rascore. It lets generic rascore code notify AMDGPU about RAS events, allocate or describe PSP/TA GPU memory, inspect GPU status, generate event sequence numbers, lock reset state, and retrieve device metadata.

## Important APIs/Data Structures

- `amdgpu_ras_sys_fn` is the exported `struct ras_sys_func` table installed into `ras_core_config`.
- Event callbacks include `amdgpu_ras_sys_event_notifier()`, fatal-event detection, poison-consumption notification, and sequence-number generation.
- Status/resource callbacks include `amdgpu_ras_sys_check_gpu_status()`, `amdgpu_ras_sys_get_device_system_info()`, `amdgpu_ras_sys_gpu_reset_lock()`, `amdgpu_ras_sys_detect_ras_interrupt()`, `amdgpu_ras_sys_get_gpu_mem()`, and `amdgpu_ras_sys_put_gpu_mem()`.
- `enum gpu_mem_type` cases map to PSP ring, command, fence, firmware, and RAS TA shared-memory buffers.

## Control Flow

- Rascore calls `ras_notifier` with a `ras_notify_event`; the notifier schedules bad-page work, sends poison PASID callbacks, reserves pages, handles fatal errors, updates DPM bad-page metadata, logs RMA events, requests GPU reset, or brackets event processing.
- Sequence-number generation selects an event type from the rascore sequence kind, uses XGMI hive state when available, increments atomic sequence/count state, and reuses the last fatal sequence during recovery.
- GPU memory lookup switches on `gpu_mem_type` and fills a `gpu_mem_block` from PSP/TA buffer state, validating that BO, size, MC address, and CPU address are all present.

## Dependencies

- Depends on AMDGPU RAS manager, reset, DPM, PSP, XGMI hive, bad-page reservation, RMA logging, PASID notification, and global interrupt state.
- Implements the callback contract defined in rascore `struct ras_sys_func`.
- Uses Linux time, atomics, and reset-domain semaphores.

## Integration Points

- Installed by `amdgpu_ras_mgr_create_ras_core()` as `init_config.sys_fn`.
- Called throughout rascore for operations that must be delegated to the host driver rather than implemented in generic RAS logic.
- Connects rascore RAS events to AMDGPU user-visible logs, DPM firmware notifications, GPU reset flow, and PSP memory resources.

## Risks

- Event notifier cases dereference `data` for several events; a wrong payload type causes invalid reset flags, page addresses, or counters.
- Sequence numbering is shared with XGMI hive state, so lock/ref handling around `amdgpu_get_xgmi_hive()` must remain correct.
- `amdgpu_ras_sys_get_gpu_mem()` treats missing PSP/TA memory as `-ENOMEM`; rascore callers must handle partial firmware initialization.
- `put_gpu_mem` is currently a no-op, so ownership remains with AMDGPU PSP contexts.

## Test/Build Signals

- Build signal: resolves all AMDGPU RAS, PSP, DPM, reset, and rascore callback symbols.
- Runtime signal: rascore events produce expected AMDGPU actions such as bad-page work scheduling, DPM updates, RMA logs, and reset requests.
- Failure signal: invalid GPU memory errors, missing sequence numbers, or ignored notifier events indicate callback integration issues.
