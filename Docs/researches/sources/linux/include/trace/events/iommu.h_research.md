# Research: sources/linux/include/trace/events/iommu.h

## Purpose
`iommu.h` defines IOMMU tracepoints for group membership, domain attachment, map/unmap, and IO page faults.

## Important APIs/data structures
- `TRACE_SYSTEM` is `iommu`.
- Trace events: `map`, `unmap`, `add_device_to_group`, `remove_device_from_group`, `attach_device_to_domain`, `io_page_fault`
- Event classes/templates: `iommu_group_event`, `iommu_device_event`, `iommu_error`
- Event classes record group ids, device names, IOVA, physical address, size/unmapped size, protection flags, and fault reason.

## Control flow
IOMMU core emits group add/remove, device attach, map/unmap operations, and page fault events as DMA translation state changes.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; depends on device and IOMMU domain/fault data supplied by IOMMU core/drivers.

## Integration points
Supports DMA mapping and isolation diagnostics across IOMMU drivers and device assignment flows.

## Risks
Map/unmap tracing can be very high-volume; device name strings may not uniquely identify all function contexts.

## Test/build signals
Compile validates IOMMU tracepoint users; runtime signal is `events/iommu/*` during DMA map/unmap or fault scenarios.
