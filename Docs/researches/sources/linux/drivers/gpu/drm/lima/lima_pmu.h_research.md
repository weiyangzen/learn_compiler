# Research: sources/linux/drivers/gpu/drm/lima/lima_pmu.h

## Purpose
This header declares power management unit support for Mali IP blocks in Lima.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and exposes lifecycle functions `lima_pmu_resume`, `lima_pmu_suspend`, `lima_pmu_init`, and `lima_pmu_fini`.

## Control Flow
The implementation powers GPU domains up/down through PMU command registers and integrates with device-level suspend/resume.

## Dependencies
It depends on Lima IP state and PMU register definitions in the C implementation.

## Integration Points
`lima_device.c` includes PMU in the IP descriptor table and calls its lifecycle functions during probe, remove, suspend, and resume.

## Risks
Wrong PMU masks can leave required GPU blocks powered off or fail to quiesce them. Optional PMU presence means callers rely on IP descriptor `present` handling.

## Test/Build Signals
Build validates function declarations. Runtime signals include successful PMU init, resume with all required domains powered, and suspend without busy hardware.
