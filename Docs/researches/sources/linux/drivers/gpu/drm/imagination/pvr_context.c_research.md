# Research: sources/linux/drivers/gpu/drm/imagination/pvr_context.c

## Purpose
This file creates, destroys, and tracks PowerVR rendering/compute/transfer contexts. It maps userspace context creation arguments into firmware context objects, queues, VM associations, priorities, and device/file xarray handles.

## Important APIs/data structures
Public APIs are `pvr_context_create()`, `pvr_context_destroy()`, `pvr_context_put()`, `pvr_destroy_contexts_for_file()`, `pvr_context_device_init()`, and `pvr_context_device_fini()`. Internal helpers remap priority, choose firmware object size by context type, process static context state streams, initialize render/compute/transfer firmware data, create/destroy/kill queues, and release contexts through `kref`.

## Control flow
Context creation validates flags/type/priority, looks up the VM context, allocates local firmware data, creates queues for the context type, processes static context state, creates the firmware object, allocates a device context ID, allocates a file handle, and links the context to the file list. Destroy removes the file handle, kills queues to stop future submission, and drops the handle reference. Final release removes the device ID/list entry, destroys queues and firmware object, frees local data, drops VM context, and frees the object.

## Dependencies
The file depends on UAPI context/job types, firmware object helpers, queue creation, VM context lookup/unmap, stream processing, DRM auth/master checks, capabilities, xarrays, lists, spinlocks, and krefs.

## Integration points
`pvr_drv.c` invokes context create/destroy ioctls. Queue/job code uses context objects to submit work. Device reset/file-close paths use the context lists and lookup IDs.

## Risks
High priority requires privilege or DRM master; mistakes here can expose scheduling priority. The dual xarray registration means error paths must handle races after the device ID is visible. File teardown must unmap VM state for contexts that still have outstanding references.

## Test/build signals
Runtime signals include successful context lifecycle ioctls for each context type, correct rejection of invalid static state, no leaked xarray entries on close, and no queue use after destroy.
