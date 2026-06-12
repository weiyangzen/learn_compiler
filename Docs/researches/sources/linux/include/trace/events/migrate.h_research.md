# Research: sources/linux/include/trace/events/migrate.h

## Purpose
`migrate.h` defines page migration tracepoints for migration attempts, start metadata, and migration PTE install/removal.

## Important APIs/data structures
- `TRACE_SYSTEM` is `migrate`.
- Trace events: `mm_migrate_pages`, `mm_migrate_pages_start`, `set_migration_pte`, `remove_migration_pte`
- Event classes/templates: `migration_pte`
- Events record success/failure counts, THP/large-folio split counts, migrate mode, reason, destination node, retry/pass counts, and migration PTE PFN/order.

## Control flow
Migration code emits start metadata before a migration batch, summary results afterward, and PTE events when migration entries are set or removed.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; uses migrate mode/reason enums and folio/PTE data from MM migration code.

## Integration points
Supports NUMA balancing, compaction, memory hotplug, and reclaim diagnostics involving page movement.

## Risks
Summary counters can hide individual page causes; enum/string mappings must track migration reason changes.

## Test/build signals
Build validates MM migration tracepoint call sites; runtime signal is `events/migrate/*` during compaction, NUMA balancing, or mbind/move_pages.
