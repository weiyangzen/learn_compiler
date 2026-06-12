# Research: sources/linux/drivers/gpu/drm/xe/xe_dep_scheduler.h

## Purpose
`xe_dep_scheduler.h` declares the public interface for creating, destroying, and accessing a generic Xe dependency scheduler.

## Important APIs/Data Structures
- Opaque `struct xe_dep_scheduler`.
- `xe_dep_scheduler_create()` constructs a scheduler for a device, optional submit workqueue, name, and job limit.
- `xe_dep_scheduler_fini()` tears it down.
- `xe_dep_scheduler_entity()` returns the DRM scheduler entity used for job submission.

## Control Flow
Consumers create a scheduler during subsystem initialization, submit dependency jobs to the returned entity, and destroy the scheduler during teardown after jobs are drained or otherwise quiesced.

## Dependencies
The header forward-declares DRM scheduler entity, workqueue, `xe_device`, and the scheduler object. The implementation depends on DRM GPU scheduler internals.

## Integration Points
Used by subsystems that need a simple dependency-aware execution queue without owning a full hardware engine scheduler. The entity returned here is the submission point for `xe_dep_job` work.

## Risks
Teardown ordering matters because scheduler fences may expose scheduler state through timeline names. Consumers must not finalize while jobs can still be submitted.

## Test/Build Signals
Compile coverage validates signatures. Runtime signals include successful scheduler creation under allocation pressure and dependency jobs executing only after input fences resolve.
