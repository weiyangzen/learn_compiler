# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gk20a_devfreq.c

## Purpose
This file connects Tegra nouveau clocks to Linux devfreq using PMU idle counters as utilization signals. It supports GK20A/GM20B-style `gk20a_clk` and GP10B-style `gp10b_clk` storage.

## Important APIs/Data Structures
Public APIs are `gk20a_devfreq_init`, `gk20a_devfreq_resume`, and `gk20a_devfreq_suspend`. `struct gk20a_devfreq` stores the devfreq device, mapped registers, simple-ondemand governor data, and busy/total timing. Static helpers configure PMU counters, read/reset counters, compute utilization, and implement `devfreq_dev_profile` callbacks.

## Control Flow
Init allocates managed state, adds OPPs from static pstates, initializes PMU idle counters, resets accounting, sets initial frequency, configures the governor, and registers devfreq. Polling calls `get_dev_status`, which reads current clock, updates utilization from PMU total/busy counters, resets counters, and returns nanosecond busy/total values. Target selection chooses the first pstate meeting the requested frequency and applies it to AC and DC user states.

## Dependencies
The file depends on Linux devfreq, PM OPP, platform device helpers, DRM managed allocation, nouveau DRM device data, NVKM clock functions, Tegra register mappings, and `gk20a.h`/`gp10b.h`.

## Integration Points
`gk20a_clk_init`, `gm20b_clk_init`, and `gp10b_clk_init` call `gk20a_devfreq_init`. The devfreq target path integrates with generic `nvkm_clk_ustate`, so frequency scaling still flows through the normal pstate worker.

## Risks
The utilization debug print divides by `status->total_time / 100`, which can be zero for very small intervals. Chipset dispatch in `dev_to_gk20a_devfreq` must stay aligned with clock object type. OPP add failures are not checked per pstate.

## Test/Build Signals
Build depends on `CONFIG_PM_DEVFREQ`. Runtime signals include devfreq device registration, OPP visibility, PMU counter increments, suspend/resume working through `devfreq_suspend_device`/`devfreq_resume_device`, and pstate changes under load.
