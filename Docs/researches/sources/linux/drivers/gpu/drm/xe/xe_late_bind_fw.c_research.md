# Research: sources/linux/drivers/gpu/drm/xe/xe_late_bind_fw.c

## Purpose
`xe_late_bind_fw.c` manages Xe late-binding firmware payloads delivered through the Intel MEI late-bind component interface. The current firmware ID handled here is fan-control firmware, loaded from a device-specific blob and pushed asynchronously to MEI.

## Important APIs/Data Structures
Public APIs are `xe_late_bind_init()`, `xe_late_bind_fw_load()`, and `xe_late_bind_wait_for_worker_completion()`. The implementation uses `struct xe_late_bind`, `struct xe_late_bind_fw`, and `struct xe_late_bind_component` from `xe_late_bind_fw_types.h`.

Important helpers parse firmware containers: `parse_lb_layout()` finds an FPT entry, then `parse_cpd_header()` finds the CPD manifest and records the `gsc_version`. `xe_late_bind_work()` performs the asynchronous `push_payload()` operation with retry handling.

## Control Flow
`xe_late_bind_init()` exits if the device lacks late-bind support or required MEI components are not built. Otherwise it registers a typed component, registers a managed cleanup action, initializes an ordered workqueue, probes available firmware blobs, and queues firmware loads.

Firmware initialization checks fan count for fan-control payloads, builds a path like `xe/fan_control_8086_<device>_<subvendor>_<subdevice>.bin`, requests it without warnings, validates the maximum 4 KiB size, parses version metadata, copies the payload into DRM-managed memory, and initializes work. Loading queues work only when the component has been added and late-bind is not disabled.

## Dependencies
The file depends on Linux component framework, firmware loader, delays, DRM managed memory, Intel MEI late-bind component interfaces, i915 component IDs, pcode fan-count reads, and Xe PM runtime references.

## Integration Points
The component bind callback stores MEI ops and device pointers; unbind flushes pending workers and clears ops. PM resume paths can call `xe_late_bind_fw_load()` and can use `disable` to suppress reload. The hwmon/fan-control stack benefits from the firmware after it is pushed.

## Risks
The worker can be queued before MEI binding and waits up to 20 seconds; failure clears the payload so the driver will not retry later. `parse_lb_layout()` returns errors before releasing firmware in one path, so caller ownership and cleanup are sensitive. Upload retries only continue on `-EBUSY`; positive status codes are interpreted through late-bind status strings.

## Test/Build Signals
Build coverage requires `CONFIG_INTEL_MEI_LB` and `CONFIG_INTEL_MEI_GSC` for active integration. Runtime signals include component bind/unbind callbacks, firmware request debug logs, a `drm_info()` line with firmware version, and successful `push_payload()` logs. Missing firmware is treated as nonfatal.
