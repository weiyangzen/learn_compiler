# Research: sources/linux/drivers/gpu/drm/msm/msm_perf.c

## Purpose
This debugfs-only file exposes a streaming GPU performance counter view under debugfs for MSM GPUs.

## Important APIs/Data Structures
The central state is `struct msm_perf_state`, storing the DRM device, open flag, sample counter, read lock, formatting buffer, and next sample jiffies. Public debugfs lifecycle functions are `msm_perf_debugfs_init()` and `msm_perf_debugfs_cleanup()`. File operations are `perf_open()`, `perf_read()`, and `perf_release()`.

## Control Flow
Opening the debugfs file requires a GPU, serializes on `gpu->lock`, enforces single-open semantics, starts GPU perf counters, and schedules the next sample. Reads refill a small text buffer with a header every 32 rows or with a sampled busy percentage and hardware counters every `SAMPLE_TIME`. Release stops perf counters and clears the open flag.

## Dependencies
It depends on `CONFIG_DEBUG_FS`, Linux debugfs and uaccess, DRM minor/device state, and GPU perf counter helpers from `msm_gpu.c`.

## Integration Points
`msm_perf_debugfs_init()` creates the `perf` file on the first DRM minor. The data path calls `msm_gpu_perfcntr_start()`, `msm_gpu_perfcntr_sample()`, and `msm_gpu_perfcntr_stop()`.

## Risks
Only one reader can open the file, so profiling tools must coordinate. Read sleeps are interruptible and can return `-ERESTARTSYS`. The output buffer is fixed-size and assumes counter names and count fit. Cleanup must not run while userspace still holds the debugfs file.

## Test/Build Signals
Signals include `perf` appearing in debugfs, single-open returning `-EBUSY` for a second reader, periodic busy/counter rows, and counters stopping when the file is closed.
