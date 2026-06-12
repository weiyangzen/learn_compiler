# Research: sources/linux/drivers/gpu/drm/imagination/pvr_hwrt.h

## Purpose
`pvr_hwrt.h` declares the render-target dataset model used by job submission, free-list recovery, and file cleanup.

## Important APIs/data structures
It defines `struct pvr_hwrt_data`, containing the per-RT firmware object, local FWIF data copy, free-list linkage, optional SRTC/RAA firmware objects, and back pointer to the dataset. `struct pvr_hwrt_dataset` owns a refcount, device pointer, common firmware object/data, two HWRT data entries, two free-list references, and `max_rts`. Inline APIs provide refcounted dataset and data lookup/put/get.

## Control flow
Userspace creates a dataset through `pvr_hwrt_dataset_create()` and receives a handle stored elsewhere. Jobs call `pvr_hwrt_data_lookup()` to get one RT data entry and hold the dataset reference until job release. File teardown calls `pvr_destroy_hwrt_datasets_for_file()` to erase all handles and drop initial references.

## Dependencies
The header includes kref, list, xarray, UAPI HWRT arguments, `pvr_device.h`, and shared Rogue FWIF definitions. It forward-declares free-list and firmware-object types to limit dependencies.

## Integration points
`pvr_job.c` uses HWRT data in geometry/fragment command construction and DMA reservation dependencies. `pvr_free_list.c` sees `freelist_node` entries during reconstruction. `pvr_hwrt.c` provides the allocation and teardown implementation.

## Risks
`pvr_hwrt_data_lookup()` returns a pointer inside a refcounted dataset; callers must release it with `pvr_hwrt_data_put()` rather than freeing it directly. The fixed array sizes mirror FWIF static assumptions and should not be changed independently. Free-list references must outlive all HWRT data entries.

## Test/build signals
Build signals include FWIF type and array-size consistency. Runtime signals include successful handle lookup, stable dataset lifetime while jobs are queued, and clean teardown after per-file handle destruction.
