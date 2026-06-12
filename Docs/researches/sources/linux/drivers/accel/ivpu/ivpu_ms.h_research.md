# Research: sources/linux/drivers/accel/ivpu/ivpu_ms.h

## Purpose
`ivpu_ms.h` defines the per-session metric-streamer state object and exports the metric-streamer ioctl and cleanup API used by the IVPU driver.

## Important APIs/data structures
- `struct ivpu_ms_instance` holds the metric-group mask, linked-list node, backing BO, active/inactive buffer VPU addresses and CPU pointers, per-buffer size, and leftover-byte tracking for partial reads.
- Declared user APIs: `ivpu_ms_start_ioctl()`, `ivpu_ms_stop_ioctl()`, `ivpu_ms_get_data_ioctl()`, `ivpu_ms_get_info_ioctl()`.
- Declared cleanup helpers: `ivpu_ms_cleanup()` for one file and `ivpu_ms_cleanup_all()` for every live context on a device.

## Control flow
- The header models a start/read-or-query/stop lifecycle around `struct ivpu_ms_instance`.
- Cleanup functions imply ownership by the file-private object and a requirement to stop active firmware streaming before BO teardown.

## Dependencies
- Includes `linux/list.h` because instances are kept in per-file linked lists.
- Forward-declares DRM, BO, device, and file-private structures rather than including their full definitions.

## Integration points
- IVPU DRM ioctl dispatch includes this header to expose metric-streamer commands.
- PM/recovery code includes it to stop all active metric streamers during resets.
- BO management is implicit because each instance stores an `ivpu_bo *`.

## Risks
- The struct captures both firmware-visible and CPU-visible buffer pointers; callers must keep them synchronized through the implementation helpers.
- Partial-read state fields (`leftover_bytes`, `leftover_addr`) make the object stateful across user calls and sensitive to ordering.

## Test/build signals
- Build signal: the header must remain compatible with both file-private state and firmware metric-streamer helpers.
- Behavioral validation should cover lifecycle correctness and cleanup-on-close/recovery, which are the primary contracts exposed here.
