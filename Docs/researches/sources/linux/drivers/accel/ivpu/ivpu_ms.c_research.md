# Research: sources/linux/drivers/accel/ivpu/ivpu_ms.c

## Purpose
`ivpu_ms.c` implements IVPU metric-streamer user APIs. It creates per-file metric-streaming sessions, allocates shared buffers for firmware-produced samples, copies data or metadata to user space, and cleans sessions up on close or recovery.

## Important APIs/data structures
- `struct ivpu_ms_instance` from `ivpu_ms.h` tracks a metric-group mask, BO backing storage, double-buffer pointers/VPU addresses, and leftover unread bytes.
- User entrypoints: `ivpu_ms_start_ioctl()`, `ivpu_ms_stop_ioctl()`, `ivpu_ms_get_data_ioctl()`, `ivpu_ms_get_info_ioctl()`.
- Cleanup helpers: `ivpu_ms_cleanup()` and `ivpu_ms_cleanup_all()`.
- Firmware interaction is entirely through the metric-streamer JSM helpers in `ivpu_jsm_msg.h`.

## Control flow
- `ivpu_ms_start_ioctl()` validates arguments, runtime-resumes the device, rejects duplicate metric-group masks, queries the firmware for sample size, allocates a double-buffer BO sized from `read_period_samples`, then starts firmware streaming into the active half.
- `ivpu_ms_get_data_ioctl()` either asks firmware how much unread data exists, or copies actual data to user space. Data movement first drains any leftover bytes from the previous update, then requests a firmware buffer swap via `ivpu_jsm_metric_streamer_update()`, swaps active/inactive buffers locally, and copies from the newly inactive buffer.
- `ivpu_ms_get_info_ioctl()` can query required metadata size only, or reuse a lazily created info BO to fetch metadata into device-visible memory and copy it out to user space.
- `ivpu_ms_stop_ioctl()` removes the matching instance, sends a stop command, frees the BO, and releases the tracking object.
- Cleanup paths runtime-resume the device, free the info BO, and stop/free every remaining metric-streamer instance for a file or all files.

## Dependencies
- Runtime PM via `ivpu_rpm_get()`, `ivpu_rpm_put()`, and direct `pm_runtime_get_sync()/put_autosuspend()` in cleanup.
- BO allocation and mapping through `ivpu_bo_create_global()`, `ivpu_bo_size()`, and `ivpu_bo_vaddr()`.
- Firmware protocol wrappers from `ivpu_jsm_msg.h`.
- Per-file list/mutex state from `ivpu_drv.h`.

## Integration points
- User space reaches this file through IVPU metric-streamer ioctls.
- `ivpu_pm.c` recovery/reset paths call `ivpu_ms_cleanup_all()` to stop firmware streamers before rebooting the device.
- The file-private object owns the session list, so metric-streamer lifetime is scoped to a DRM file descriptor.

## Risks
- The double-buffer protocol assumes firmware writes the newly requested buffer while the host reads the previous one; host/firmware disagreement here would corrupt sample delivery.
- `copy_leftover_bytes()` and `copy_samples_to_user()` maintain partial-read state; bugs would duplicate or skip samples across calls.
- Start-time buffer sizing depends on firmware-reported sample size and a multiplier. Large user requests are bounded only by the global range size.
- Cleanup uses runtime PM directly rather than `ivpu_rpm_get()`, so suspend-state anomalies could surface differently than the ordinary ioctl paths.

## Test/build signals
- Build signal: this file depends on the JSM metric-streamer protocol and the IVPU BO allocator.
- Runtime signals include `IOCTL` debug messages, start-time sample size/max data size outputs, and metric-streamer error returns from firmware.
- Key validation cases are: duplicate-start rejection, zero-copy size query, partial reads with leftovers, metadata fetch with too-small user buffers, and cleanup during device recovery.
