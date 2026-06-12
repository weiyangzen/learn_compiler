# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/timer.c

## Purpose
Provides a small polling timer helper based on the NVIF device time counter.

## Important APIs/data structures
Exports `nvif_timer_wait_init()` and `nvif_timer_wait_test()`. Uses `struct nvif_timer_wait` fields `device`, `limit`, `time0`, `time1`, and `reads`.

## Control flow
Initialization records the target device and timeout limit. Each test reads device time; the first read seeds start/current time, repeated identical reads increment a guard counter, and elapsed time beyond the limit returns `-ETIMEDOUT`.

## Dependencies
Depends on `nvif_device_time()` and monotonic device timer behavior.

## Integration points
Used by NVIF polling loops that need device-time based timeout checks rather than jiffies.

## Risks
If the hardware timer stops or returns a constant value, the 16 identical-read guard returns timeout. If device time wraps unexpectedly, elapsed comparisons can misbehave.

## Test/build signals
Runtime validation includes successful waits on ticking hardware and timeout on deliberately unsatisfied conditions. Build depends on NVIF timer/device headers.
