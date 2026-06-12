# Research: sources/linux/include/trace/events/compaction.h

## Purpose
This header defines the `compaction` trace system for memory compaction. It exposes page isolation, migration, compaction begin/end, suitability/defer decisions, direct compaction attempts, and kcompactd sleep/wake behavior.

## Important APIs/Data Structures
Event classes include `mm_compaction_isolate_template`, `mm_compaction_suitable_template`, `mm_compaction_defer_template`, and `kcompactd_wake_template`. Events record PFN ranges, scanned/taken pages, migrated/failed counts, compact control cursors, zone node/type, order, status, GFP flags, defer counters, and kcompactd wake parameters.

## Control Flow
Isolation events fire as migrate/free pages are scanned. Under `CONFIG_COMPACTION`, begin/end events snapshot `compact_control` migration and free PFNs, direct compaction records order/GFP/priority, suitability/defer classes record zone state, and kcompactd events record node/order/highest zone.

## Dependencies
It includes `linux/types.h`, `linux/list.h`, `linux/tracepoint.h`, and `trace/events/mmflags.h`. It uses `COMPACTION_STATUS`, `ZONE_TYPE`, `show_gfp_flags()`, `zone_to_nid()`, and `zone_idx()`.

## Integration Points
Memory management code uses `compaction:*` events for diagnosing allocation latency, fragmentation, compaction failures, and background compaction wakeups.

## Risks
Most detailed events are gated by `CONFIG_COMPACTION`, so tooling must handle absent events. The wake print format preserves the older `classzone_idx` field name for ABI compatibility.

## Test/Build Signals
Signals include successful builds with and without `CONFIG_COMPACTION`, generated status and zone symbolic output, and runtime traces during direct compaction, migration, defer decisions, and kcompactd wake/sleep cycles.
