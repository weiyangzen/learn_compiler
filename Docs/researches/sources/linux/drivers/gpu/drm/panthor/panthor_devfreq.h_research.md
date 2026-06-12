# Research: sources/linux/drivers/gpu/drm/panthor/panthor_devfreq.h

## Purpose
Declares the public Panthor devfreq interface used by device lifecycle, scheduling activity tracking, and fdinfo reporting.

## Important APIs and Data Structures
The header forward-declares `struct panthor_devfreq` and `struct panthor_device`, then exposes initialization, suspend/resume, busy/idle recorders, and `panthor_devfreq_get_freq()`. It also forward-declares devfreq and thermal-cooling types but does not expose the private devfreq state layout.

## Control Flow
There is no executable flow. Expected call order is init during device setup, record-busy/idle during workload transitions, suspend/resume across runtime/system PM, and get-frequency for reporting.

## Dependencies
Depends on the implementation in `panthor_devfreq.c` and on consumers passing a fully initialized `panthor_device` whose `devfreq` pointer is valid after init.

## Integration Points
Included by `panthor_device.c` for init and PM transitions, by `panthor_drv.c` for fdinfo current frequency, and by any scheduler/power code that reports GPU busy state.

## Risks
Calling record or get functions before `panthor_devfreq_init()` would dereference missing state. The implementation guards a missing `devfreq->devfreq` device but assumes `ptdev->devfreq` itself exists.

## Test and Build Signals
Build success checks prototype consistency. Runtime validation is indirect through devfreq registration, PM transitions, and fdinfo frequency output.
