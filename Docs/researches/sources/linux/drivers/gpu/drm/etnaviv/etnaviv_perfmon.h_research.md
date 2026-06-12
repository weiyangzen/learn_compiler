# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_perfmon.h

## Purpose
`etnaviv_perfmon.h` declares the small public interface between submit/GPU code and the Etnaviv performance-monitor implementation.

## Important APIs/Data Structures
`struct etnaviv_perfmon_request` stores request flags, domain index, signal index, userspace sequence number, mapped BO pointer, and BO offset. Public functions expose domain query, signal query, request validation, and processing: `etnaviv_pm_query_dom()`, `etnaviv_pm_query_sig()`, `etnaviv_pm_req_validate()`, and `etnaviv_perfmon_process()`.

## Control Flow
The header has no independent runtime flow. Submit code fills `struct etnaviv_perfmon_request` after validating UAPI requests; GPU sync-point code later passes each request to `etnaviv_perfmon_process()` before or after command execution depending on flags.

## Dependencies
It forward-declares GPU and DRM perfmon UAPI structs. The implementation requires generated register headers and GPU MMIO helpers, but those dependencies are intentionally hidden from callers.

## Integration Points
Used by `etnaviv_gem_submit.c` for validation/storage and by `etnaviv_gpu.c` for pre/post sampling sync points. UAPI query ioctls can use the query functions to enumerate supported domains and signals.

## Risks
`bo_vma` is a raw mapped pointer into a GEM object; callers must ensure the mapping remains valid until the sync point completes. `offset` is expressed as a u32 element offset in processing, so submit validation must align with that interpretation.

## Test/Build Signals
Compile users of the header alongside `etnaviv_perfmon.c`. Runtime signals include PMR sequence update visibility to userspace and correct handling of pre/post request flags.
