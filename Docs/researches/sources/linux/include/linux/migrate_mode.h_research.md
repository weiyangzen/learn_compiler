# Research: sources/linux/include/linux/migrate_mode.h

## Purpose
This header defines the common enums that classify how blocking page migration may be and why a migration is being attempted.

## Important APIs/Data Structures
`enum migrate_mode` contains `MIGRATE_ASYNC`, `MIGRATE_SYNC_LIGHT`, and `MIGRATE_SYNC`. `enum migrate_reason` names migration sources such as compaction, memory failure, memory hotplug, syscall/cpuset, mempolicy mbind, NUMA misplaced pages, contiguous ranges, long-term pins, demotion, and DAMON.

## Control Flow
There is no executable control flow. Migration callers pass these enum values into MM migration APIs, which select retry/blocking behavior and accounting/reporting paths.

## Dependencies
The header is standalone and has no includes. It is included by `migrate.h` and by code that needs migration policy without the larger migration declarations.

## Integration Points
`migrate_mode` integrates with page/folio migration implementations to control blocking behavior. `migrate_reason` integrates with statistics, tracepoints, debug names, and policy decisions in memory-management paths.

## Risks
Changing enum ordering can affect arrays indexed by `MR_TYPES`, such as `migrate_reason_names`. Adding reasons requires keeping debug/statistical naming and switch statements synchronized.

## Test/Build Signals
Build signals are broad because many MM paths include the enum. Runtime signals are migration accounting, trace output, and correct behavior of callers that expect async, light-sync, or fully synchronous migration semantics.
