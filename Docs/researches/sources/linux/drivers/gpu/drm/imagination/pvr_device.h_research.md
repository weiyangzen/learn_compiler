# Research: sources/linux/drivers/gpu/drm/imagination/pvr_device.h

## Purpose
This header defines the central PowerVR device and file-private structures plus common register, feature, firmware, and ioctl validation helpers.

## Important APIs/data structures
`struct pvr_gpu_id`, `struct pvr_fw_version`, `struct pvr_device_data`, `struct pvr_device`, and `struct pvr_file` are the major data structures. `struct pvr_device` embeds `drm_device` and stores GPU ID, features, quirks, enhancements, firmware state, MMIO registers, clocks, power domains, reset/pwrseq, IRQ, FWCCB/KCCB, VM contexts, xarrays, queues, watchdog, reset semaphore, scheduler workqueue, and safety-event capability. Macros include `PVR_HAS_FEATURE`, `PVR_FEATURE_VALUE`, `PVR_HAS_QUIRK`, `PVR_HAS_ENHANCEMENT`, conversion helpers, BVNC packing, control-register accessors, polling helpers, cacheline rounding, and ioctl union-padding checks.

## Control flow
Driver code converts between DRM and PVR objects, reads/writes MMIO through inline helpers after device initialization, checks features/quirks through macros, and uses file-private xarrays to manage per-file handles.

## Dependencies
The header includes CCB, device-info, firmware, stream, DRM device/file/MM, Linux IO/polling/mutex/spinlock/timer/wait/workqueue/xarray headers, and forward-declares clock, firmware, and pwrseq types.

## Integration points
Almost every PowerVR source file includes this header for the device object, feature queries, register access, or file-private handle state.

## Risks
Because this is a central header, changes have wide blast radius. Inline MMIO helpers assume valid register mapping. Feature-value macros silently leave outputs unchanged when absent unless callers check return values.

## Test/build signals
Build coverage across the driver is the main signal. Runtime signals include correct register access, feature queries, ioctl padding validation, and file-handle cleanup.
