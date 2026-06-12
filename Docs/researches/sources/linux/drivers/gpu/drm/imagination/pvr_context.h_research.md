# Research: sources/linux/drivers/gpu/drm/imagination/pvr_context.h

## Purpose
This header defines PowerVR context state and public lifecycle helpers.

## Important APIs/data structures
`enum pvr_context_priority` maps internal priority levels. `struct pvr_context` contains a refcount, owning device, VM context, UAPI context type/flags, priority, firmware object and local data, firmware context ID, faulty flag, type-specific queues, file list node, and scheduler wake fence. Inline helpers select queues by job type, test/get references, look up contexts from file handles or device IDs, and expose firmware context addresses/IDs. Public functions manage context create/destroy, file cleanup, and device-level context structures.

## Control flow
Callers obtain contexts from file handles or firmware IDs, optionally retain references if still alive, use type-specific queues for job submission, and release references with `pvr_context_put()`.

## Dependencies
It includes GPU scheduler, DMA fence, kref, xarray, UAPI DRM PVR types, CCCB, device, and queue headers.

## Integration points
This is the shared contract between ioctl handling, queue/job submission, firmware event handling, and reset/file cleanup.

## Risks
Inline lookup helpers must match xarray lifetime rules. Queue selection returns type-dependent pointers, so passing an incompatible job type can fail or warn in implementation users.

## Test/build signals
Compilation validates type relationships across context users. Runtime signals include reference-safe context lookup, clean file close, and correct queue selection for render/compute/transfer jobs.
