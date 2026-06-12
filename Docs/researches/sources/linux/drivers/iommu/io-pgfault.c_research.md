# Research: sources/linux/drivers/iommu/io-pgfault.c

## Purpose
Provides the generic IOMMU I/O page fault queue framework used by IOMMU drivers to route device page requests to attached fault-capable domains and send page responses.

## Important APIs/Data Structures
Exports `iommu_report_device_fault()`, `iopf_group_response()`, `iopf_free_group()`, `iopf_queue_alloc()`, `iopf_queue_free()`, `iopf_queue_add_device()`, `iopf_queue_remove_device()`, `iopf_queue_flush_dev()`, and `iopf_queue_discard_partial()`. Uses `struct iopf_queue`, `struct iommu_fault_param`, `struct iopf_fault`, `struct iopf_group`, and `struct iommu_attach_handle`.

## Control Flow
Devices are added to a queue by installing a refcounted `fault_param` under RCU. Low-level drivers report faults; non-last faults are stored as partials, while last faults allocate a group, gather matching partials, find the appropriate attach handle by PASID or RID, and call the domain's `iopf_handler`. Responses are sent once per pending group through the device `page_response` op. Device removal invalid-responds all pending groups, frees partials, unlinks from the queue, and drops the RCU fault parameter.

## Dependencies
Depends on generic IOMMU core types, attach-handle helpers from `iommu-priv.h`, workqueue infrastructure, lists, RCU/refcounting, and per-device `iommu_ops->page_response`.

## Integration Points
Intel PRQ and other IOMMU low-level fault producers call `iommu_report_device_fault()`. Generic SVA installs an `iopf_handler` that consumes `iopf_group` work and responds with success/failure.

## Risks
Partial group lifecycle is subtle: overflow or error paths must clear partials or they can stick forever. The domain must not be freed before fault generation is blocked and queues are flushed. This subset contains an apparent duplicate local declaration `struct iopf_group *group;` in `iommu_report_device_fault()`, which would be a compile error.

## Test/Build Signals
Runtime coverage includes PRI/SVA page faults, PASID and RID routing, missing-handler invalid responses, queue flush during PASID teardown, and removal invalidating outstanding groups. Build requires generic IOMMU fault structures and attach-handle APIs.
