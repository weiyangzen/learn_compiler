# Research: sources/linux/drivers/iommu/intel/trace.h

## Purpose
Declares tracepoints for Intel IOMMU queued invalidation, page request reporting, and cache-tag assignment/flush activity.

## Important APIs/Data Structures
Trace events include `qi_submit` and `prq_report`. Event classes include `cache_tag_log` and `cache_tag_flush`, with concrete events `cache_tag_assign`, `cache_tag_unassign`, `cache_tag_flush_range`, and `cache_tag_flush_range_np`. The header uses `MSG_MAX` for PRQ descriptor decoding buffers.

## Control Flow
Trace macros define data capture fields, assignment logic, and print formats. The actual tracepoints are instantiated by `trace.c`; call sites in the Intel IOMMU code invoke generated `trace_*` functions when tracing is enabled.

## Dependencies
Depends on Linux tracepoint infrastructure and Intel IOMMU types/constants from `iommu.h`, including QI descriptor type constants, `decode_prq_descriptor()`, and `struct cache_tag`.

## Integration Points
Used by PRQ handling, queued invalidation submission, and cache-tag management to make low-level invalidation/fault behavior observable without changing functional paths.

## Risks
Trace fields dereference IOMMU, device, and cache-tag pointers, so call sites must pass live objects. Print symbolic mappings must stay synchronized with QI descriptor encodings and cache-tag type enums.

## Test/Build Signals
Build requires `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` to resolve correctly. Runtime validation is enabling `intel_iommu:*` trace events and observing decoded QI/PRQ/cache-tag events.
