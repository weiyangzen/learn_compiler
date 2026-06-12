# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_dump.h

## Purpose
This header declares Panfrost core dump support for the job scheduler. It gives other Panfrost files a small interface to request a dump for a timed-out job.

## Important APIs/Data Structures
The header forward-declares `struct panfrost_job` and declares `void panfrost_core_dump(struct panfrost_job *job);`. It contains no data definitions beyond the include guard.

## Control Flow
The header itself has no runtime logic. `panfrost_job.c` includes it and calls `panfrost_core_dump()` during scheduler timeout handling before triggering reset.

## Dependencies
The header intentionally avoids including larger Panfrost or DRM headers by using a forward declaration. The implementation depends on the full job, GEM, register, and device definitions.

## Integration Points
This is the compile-time connection between the job manager and core-dump implementation. It keeps timeout code independent from dump internals while still allowing a direct call.

## Risks
The interface assumes a live `struct panfrost_job` whose BO and mapping arrays are still valid. Any future asynchronous dumping would require a stronger ownership contract than this header currently expresses.

## Test/Build Signals
Build signals include no missing prototype warnings and successful linking with `panfrost_dump.o`. Runtime validation comes from a job timeout invoking the implementation without use-after-free of job resources.
