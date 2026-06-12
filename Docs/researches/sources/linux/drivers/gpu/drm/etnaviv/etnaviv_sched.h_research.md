# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_sched.h

## Purpose
`etnaviv_sched.h` exposes the minimal scheduler interface for Etnaviv submit and GPU setup code.

## Important APIs/Data Structures
It includes `<drm/gpu_scheduler.h>`, forward-declares `struct etnaviv_gpu`, defines `to_etnaviv_submit()` to recover `struct etnaviv_gem_submit` from an embedded `struct drm_sched_job`, and declares `etnaviv_sched_init()`, `etnaviv_sched_fini()`, and `etnaviv_sched_push_job()`.

## Control Flow
The header has no standalone flow. The inline conversion helper is used by scheduler callbacks to move from DRM scheduler generic jobs to Etnaviv submit objects.

## Dependencies
It depends on the submit structure embedding `sched_job` under the expected member name and on DRM scheduler types.

## Integration Points
`etnaviv_gem_submit.c` calls `etnaviv_sched_push_job()` after validation, pinning, and fence setup. `etnaviv_gpu.c` initializes/finalizes the scheduler during component bind/unbind.

## Risks
`to_etnaviv_submit()` is container-based; any change to the submit embedding must remain consistent. Public function ordering also matters because scheduler init must precede submit pushes and fini must happen after pending jobs are drained or stopped.

## Test/Build Signals
Compile signals include all files including this header. Runtime signals are covered by scheduler init, submit push, timeout recovery, and job cleanup paths.
