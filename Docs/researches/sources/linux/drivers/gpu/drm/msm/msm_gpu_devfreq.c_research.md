# Research: sources/linux/drivers/gpu/drm/msm/msm_gpu_devfreq.c

## Purpose
This file implements GPU frequency scaling integration for MSM GPUs through Linux devfreq, PM QoS boost constraints, idle clamping, and thermal cooling registration.

## Important APIs/Data Structures
The public functions are `msm_devfreq_init()`, `msm_devfreq_cleanup()`, `msm_devfreq_resume()`, `msm_devfreq_suspend()`, `msm_devfreq_boost()`, `msm_devfreq_active()`, and `msm_devfreq_idle()`. Internally it uses `struct msm_gpu_devfreq`, `msm_devfreq_profile`, `msm_devfreq_target()`, `msm_devfreq_get_dev_status()`, and hrtimer-backed `boost_work` and `idle_work`.

## Control Flow
Initialization requires `gpu->funcs->gpu_busy`, configures simple_ondemand thresholds, adds a PM QoS minimum-frequency request, creates a devfreq device, suspends it initially, registers cooling, and initializes timer work. Resume samples busy counters and resumes devfreq. Suspend marks the device suspended, suspends devfreq, and cancels idle/boost work. Active transition cancels idle work, restores any saved idle frequency, and may boost. Idle transition schedules work that optionally clamps to idle frequency while preserving a shadow target.

## Dependencies
It depends on Linux devfreq, OPP, PM QoS, devfreq cooling, kthread work, hrtimer helpers from `msm_io_utils.c`, and GPU-specific `gpu_busy`, `gpu_get_freq`, and `gpu_set_freq` hooks.

## Integration Points
`msm_gpu.c` calls resume/suspend during PM transitions and active/idle around submit retirement. Tracepoints report frequency changes. The private DRM config stores governor tuning and the `gpu_clamp_to_idle` policy.

## Risks
The file intentionally bridges different units: PM QoS uses kHz while devfreq uses Hz. Idle shadow frequency must be synchronized against devfreq callbacks with `df->devfreq->lock`; stale `idle_freq` can make the governor believe a different frequency is active. GPU-specific `gpu_busy()` must be valid only when resumed.

## Test/Build Signals
Signals include successful devfreq creation from OPP tables, frequency trace events, thermal cooling registration, correct suspend/resume behavior, and no pending hrtimer work after cleanup or suspend.
