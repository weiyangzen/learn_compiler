# Research: sources/linux/drivers/gpu/drm/lima/lima_devfreq.h

## Purpose
This header declares Lima devfreq state and helpers for GPU frequency scaling and optional cooling-device integration.

## Important APIs/Data Structures
`struct lima_devfreq` stores a `devfreq` pointer, optional cooling device, current/target busy timings, idle state, last status update time, lock, and an OPP table pointer when OPP support is enabled. Public functions initialize/finalize devfreq, record busy/idle transitions, and suspend/resume devfreq.

## Control Flow
The implementation records busy/idle time around scheduled GPU work, serves utilization data to devfreq, changes the core clock target, and tears down devfreq/cooling/OPP state at remove.

## Dependencies
It depends on Linux devfreq, thermal cooling, mutex, ktime, and OPP types plus `struct lima_device`.

## Integration Points
`lima_device.h` embeds `struct lima_devfreq`. `lima_drv.c` initializes/finalizes it during platform probe/remove. Scheduler code records busy/idle through this API.

## Risks
Incorrect busy/idle accounting skews frequency selection. Suspend/resume must avoid devfreq activity while clocks/regulators are off. Optional OPP/cooling paths require device tree data to be consistent with clock control.

## Test/Build Signals
Build requires `PM_DEVFREQ`. Runtime signals include devfreq device registration, frequency changes through OPP/clock APIs, and stable suspend/resume.
