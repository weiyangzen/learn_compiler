# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_devfreq.h

## Purpose
This header declares Panfrost devfreq state and lifecycle APIs. It is the shared contract between device lifecycle code, job scheduling, fdinfo reporting, and the devfreq implementation.

## Important APIs/Data Structures
`struct panfrost_devfreq` stores the `struct devfreq` handle, optional thermal cooling device, simple-on-demand governor data, OPP-table state, current and fastest rates, busy/idle accounting timestamps, busy nesting count, and a spinlock. The header declares `panfrost_devfreq_init()`, `panfrost_devfreq_fini()`, suspend/resume helpers, and busy/idle record helpers.

## Control Flow
Consumers allocate no devfreq state directly; `struct panfrost_device` embeds this structure. Initialization fills devfreq handles and rate data. Job execution paths call record-busy when hardware work is submitted and record-idle when work completes or is canceled. Power-management paths call suspend/resume around GPU runtime state transitions.

## Dependencies
The header depends on Linux devfreq, spinlock, and ktime types. It forward-declares `struct panfrost_device`, `struct devfreq`, and `struct thermal_cooling_device` to keep include coupling limited.

## Integration Points
`panfrost_device.h` includes this header so `struct panfrost_device` can embed `struct panfrost_devfreq`. `panfrost_job.c` uses the busy/idle helpers, `panfrost_device.c` uses lifecycle and PM helpers, and `panfrost_drv.c` reads rate fields for fdinfo.

## Risks
Because busy accounting is shared by interrupt, scheduler, and reset paths, the lock and `busy_count` semantics must remain consistent with all callers. The header exposes fields directly through the embedded structure, so future invariants are not enforced at compile time. Consumers must tolerate a null `devfreq` pointer when initialization intentionally skipped devfreq.

## Test/Build Signals
Signals include successful builds of all Panfrost files including this header, no missing prototypes, and runtime validation that busy/idle updates are ignored safely when `devfreq` is null. Lockdep and scheduler timeout tests are useful for confirming concurrency assumptions.
