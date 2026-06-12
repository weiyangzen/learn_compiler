# Research: sources/linux/drivers/gpu/drm/panthor/panthor_device.c

## Purpose
Owns Panthor device bring-up, unplug, reset work, exception naming, user MMIO mapping, and runtime PM suspend/resume orchestration. It is the central sequencing layer between the platform driver and lower hardware, power, GPU, MMU, firmware, scheduler, GEM, and devfreq subsystems.

## Important APIs and Data Structures
Public entry points are `panthor_device_init()`, `panthor_device_unplug()`, `panthor_device_mmap_io()`, `panthor_device_resume()`, `panthor_device_suspend()`, and `panthor_exception_name()`. The file manages `ptdev->unplug`, `ptdev->reset`, and `ptdev->pm` fields defined in `panthor_device.h`. The static exception table maps `drm_panthor_exception_type` values to strings.

## Control Flow
Init records SoC data, initializes locks/completions, allocates a dummy latest-flush page, creates the ordered reset workqueue, obtains clocks and power domains, initializes devfreq, maps MMIO resources, enables runtime PM, resumes the device, then initializes HW, power, GPU, coherency, MMU, firmware, scheduler, and GEM before enabling autosuspend and registering DRM. Error paths unwind in reverse subsystem order. Reset work pre-resets scheduler/FW/MMU, soft-resets hardware, powers L2, post-resets MMU and FW, clears pending reset, resumes scheduler, and unplugs the device if firmware reboot fails. Suspend invalidates user MMIO mappings, cancels reset, suspends scheduler/FW/MMU/GPU/power/devfreq, disables clocks, and marks suspended. Resume enables clocks/devfreq, resumes hardware components, retries slow reset if fast resume fails, resumes scheduler, remaps user MMIO on demand, and marks active.

## Dependencies
Depends on platform resources, clocks, power domains, runtime PM, DRM managed cleanup, DRM device registration, Panthor devfreq/GEM/GPU/HW/MMU/power/firmware/scheduler modules, register definitions, and VM fault helpers.

## Integration Points
Called by `panthor_probe()` and `panthor_remove()` in `panthor_drv.c`. Reset is scheduled by GPU/FW paths through the inline helper in `panthor_device.h`. User MMIO mapping is reached from `panthor_mmap()` after the per-file offset adjustment. Firmware, scheduler, MMU, GPU, and power modules all rely on this file's suspend/resume and unplug ordering.

## Risks
Subsystem order is critical: firmware requires MMU/GPU/power, scheduler requires firmware, and unplug must prevent new DRM access before hardware teardown. Runtime PM resume failures set `recovery_needed` and require the wrapper in `panthor_device.h` to clear PM runtime error state. User MMIO mappings must be invalidated while `mmio_lock` is held to avoid external aborts when power is off. Reset work can race with suspend/remove, so state checks and `drm_dev_enter()` are essential.

## Test and Build Signals
Build requires all Panthor subsystem symbols and PM/domain APIs. Runtime signals include successful platform probe and DRM registration, clean autosuspend/resume, valid user latest-flush MMIO faults, successful GPU reset after hangs, and no use-after-unplug hardware access.
