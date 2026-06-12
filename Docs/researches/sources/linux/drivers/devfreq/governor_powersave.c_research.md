# Research: sources/linux/drivers/devfreq/governor_powersave.c

## Purpose
This file implements the complementary simple devfreq governor: always request the lowest available frequency.

## Important APIs/data structures
- `devfreq_powersave_func()`: sets `*freq = DEVFREQ_MIN_FREQ`.
- `devfreq_powersave_handler()`: on `DEVFREQ_GOV_START`, calls `update_devfreq()` while holding `devfreq->lock`.
- `struct devfreq_governor devfreq_powersave`: exported under `DEVFREQ_GOV_POWERSAVE`.

## Control flow
- The governor is registered at `subsys_initcall`.
- On governor start it forces an immediate target recomputation, which the core clamps against current OPP and QoS constraints.
- There is no monitoring loop, event handling beyond start, or governor-specific sysfs.
- Module exit unregisters the governor.

## Dependencies
- Devfreq core and governor framework.

## Integration points
- Used by drivers or userspace that want the minimum-performance operating point subject to core constraints.
- Appears in mutable governor lists unless the bound device uses an immutable governor.

## Risks
- Always requesting minimum frequency can under-serve latency-sensitive or throughput-sensitive devices unless another subsystem raises the floor through QoS or thermal policy.
- The governor itself has no hysteresis or safety logic.

## Test/build signals
- Successful registration exposes `powersave` through devfreq governor enumeration.
- Runtime behavior should pin the target to the lowest legal OPP immediately after start.
