# Research: sources/linux/drivers/gpu/drm/lima/lima_pmu.c

## Purpose
This file controls Mali PMU power domains for Lima-supported GPUs.

## Important APIs/Data Structures
Local `pmu_write`/`pmu_read` access PMU registers. `lima_pmu_wait_cmd` waits for command-complete interrupt bits. `lima_pmu_get_ip_mask` computes a power-domain mask from GPU type and present PP cores. Lifecycle functions call hardware init/fini.

## Control Flow
Init disables PMU interrupts, sets a conservative software delay, reads power status, and powers up any off domains. Suspend/fini compute or reuse the IP mask, identify currently-on domains, write power-down, and wait for completion except for the Mali-400 all-off interrupt quirk. Resume repeats power-up init.

## Dependencies
It depends on polling helpers, Lima device/IP presence, GPU id, and PMU register constants.

## Integration Points
`lima_device.c` includes PMU in its IP descriptor table and calls it during device init, runtime resume/suspend, and removal.

## Risks
Power mask calculation differs sharply between Mali-400 and Mali-450. A wrong mask can power down active blocks or leave unused domains on. PMU command waits can timeout under clock/power instability.

## Test/Build Signals
Build validates register constants. Runtime signals include successful power-up during probe/resume and successful runtime suspend without hanging PMU commands.
