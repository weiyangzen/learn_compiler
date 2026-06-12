# Research: sources/linux/drivers/gpu/drm/v3d/v3d_perfmon.c

## Purpose
Implements V3D performance monitor state, counter descriptors, start/stop collection, lookup/lifetime management, and perfmon IOCTL handlers.

## Important APIs and Data Structures
Defines counter descriptor arrays for V3D 4.2 and 7.1, and APIs `v3d_perfmon_init()`, get/put, start/stop, find, open/close file, create/destroy/get-values/get-counter/set-global IOCTLs. `struct v3d_perfmon` stores selected counters, values, ID, refcount, and file ownership.

## Control Flow
File open initializes perfmon tracking. Create validates requested counters, allocates a perfmon, assigns an ID, and records it in the file-private list. Start programs counter sources and enables counting. Stop reads counter values, disables counters when requested, and accumulates results. Get-values copies collected counts to userspace. Destroy removes the perfmon and drops references; close deletes remaining per-file monitors.

## Dependencies
Depends on V3D driver/register definitions, UAPI perfmon requests, mutex/refcount/list helpers through included driver state, and generation-specific counter descriptions.

## Integration Points
`v3d_drv.c` initializes global perfmon state and opens/closes per-file state. `v3d_gem.c` stops active perfmon during reset. Job submission can attach perfmons to work.

## Risks
Counter indexes are generation-specific and must be validated. Lifetime spans files, jobs, and resets. Global perfmon configuration can affect all users.

## Test and Build Signals
Signals include create/destroy IOCTLs, valid counter-name queries, nonzero values during GPU workloads, reset-safe stop behavior, and no leaks on file close.
