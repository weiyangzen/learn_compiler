# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_gpu.h

## Purpose
This header declares the Panfrost GPU block API used by device lifecycle, job submission, ioctl timestamp queries, and platform-compatible quirks.

## Important APIs/Data Structures
The header forward-declares `struct panfrost_device` and declares GPU init/fini, soft reset, power on/off, IRQ suspend, latest flush ID, cycle counter get/put/read, timestamp read, and the Amlogic vendor quirk function.

## Control Flow
The header has no runtime flow. It defines call boundaries: device setup calls init/fini and reset/power helpers, runtime suspend calls IRQ suspend/power off, job submit reads flush ID, and ioctls/profiling use counter helpers.

## Dependencies
The header avoids direct includes and relies on consumers already having fixed-width integer types visible. It is implemented by `panfrost_gpu.c`.

## Integration Points
Included by `panfrost_device.c`, `panfrost_drv.c`, `panfrost_job.c`, and related code needing GPU operations. Compatible data in `panfrost_drv.c` references `panfrost_gpu_amlogic_quirk()`.

## Risks
The API exposes low-level power/reset functions that must be called in the right order relative to MMU and job manager state. Counter get/put must be balanced by callers; the header cannot enforce that invariant.

## Test/Build Signals
Build signals include no missing prototypes and correct linkage. Runtime signals include successful device reset and timestamp/cycle counter operations through the declared functions.
