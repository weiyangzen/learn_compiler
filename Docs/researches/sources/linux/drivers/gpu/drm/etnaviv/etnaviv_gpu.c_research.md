# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_gpu.c

## Purpose
`etnaviv_gpu.c` owns GPU hardware bring-up, identity probing, reset, clock/runtime-PM handling, interrupt processing, fence/event completion, command submission to the front end, hang recovery, debugfs status, and platform/component driver registration for Vivante GC GPUs.

## Important APIs/Data Structures
Public APIs include `etnaviv_gpu_get_param()`, `etnaviv_gpu_init()`, `etnaviv_gpu_submit()`, `etnaviv_gpu_recover_hang()`, `etnaviv_gpu_wait_fence_interruptible()`, `etnaviv_gpu_wait_obj_inactive()`, `etnaviv_gpu_wait_idle()`, and `etnaviv_gpu_start_fe()`. Internal structures include `struct etnaviv_fence`, event slots in `struct etnaviv_gpu`, and platform/component ops.

## Control Flow
Probe allocates `struct etnaviv_gpu`, maps MMIO, requests reset/IRQ/clocks, enables runtime PM, and registers a component. Bind creates the workqueue, scheduler, fence context, xarray, and sync-point worker. `etnaviv_gpu_init()` powers the device, deasserts reset, identifies hardware, applies HWDB overrides, initializes MMU and command buffers, and programs hardware. `etnaviv_gpu_submit()` allocates event slots, creates a GPU fence, starts the FE idle loop if needed, queues optional perfmon sync points, and appends the user command buffer. IRQ handling acknowledges faults/events, signals fences, schedules sync-point work, and frees events.

## Dependencies
The file depends on `state.xml.h`, `state_hi.xml.h`, command stream helpers, MMU ops, perfmon, scheduler, runtime PM, clocks, reset controls, thermal cooling, DRM fences, and component framework.

## Integration Points
It connects scheduler jobs from `etnaviv_sched.c` to hardware, exposes params to DRM ioctls, uses `etnaviv_iommu_restore()` for context programming, and reports MMU faults to `drm_sched_fault()`.

## Risks
State transitions span runtime PM, IRQ, workqueue, and scheduler locks. Event allocation holds runtime-PM references per event, so missed `event_free()` leaks power refs. Hang recovery resets all events and resubmits jobs. The researched source includes a duplicated `clk_prepare_enable(gpu->clk_shader)` assignment, a likely compile/review signal.

## Test/Build Signals
Build with `CONFIG_DRM_ETNAVIV`, optional debugfs, PM, and thermal variants. Runtime checks include GPU identity logs, successful reset/init, fence completion, MMU fault reporting, suspend/resume idleness, hang recovery with core dump, and debugfs register dumps.
