# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/virtual-memory.json

## Purpose
Defines Alder Lake virtual-memory PMU events for both hybrid core classes. The table covers demand-load and demand-store DTLB misses, page-walk activity, completed walks by page size, STLB hits, ITLB misses, and retired memory operations that missed the DTLB.

## Important APIs/data structures
The top-level structure is a JSON array with 29 entries. 29 entries define raw PMU aliases with `EventName`; representative names include `DTLB_LOAD_MISSES.STLB_HIT`, `DTLB_LOAD_MISSES.WALK_ACTIVE`, `DTLB_LOAD_MISSES.WALK_COMPLETED`, `DTLB_LOAD_MISSES.WALK_COMPLETED`, `DTLB_LOAD_MISSES.WALK_COMPLETED_1G`, `DTLB_LOAD_MISSES.WALK_COMPLETED_2M_4M`, `DTLB_LOAD_MISSES.WALK_COMPLETED_4K`, `DTLB_LOAD_MISSES.WALK_PENDING`. The file uses explicit PMU `Unit` values: `cpu_atom`, `cpu_core`. Observed fields are `BriefDescription`, `Counter`, `CounterMask`, `Data_LA`, `Deprecated`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, `UMask`, `Unit`.

## Control flow
Perf treats this file as declarative input: model matching selects the Alder Lake map, the PMU event generator ingests each JSON object, and runtime event lookup exposes aliases such as DTLB_LOAD_MISSES.WALK_COMPLETED with the cpu_core or cpu_atom unit attached.

## Dependencies
The key dependency is the hybrid Unit field. Several names occur twice with different EventCode/UMask pairs for cpu_core and cpu_atom, so consumers must keep Unit in the event identity rather than de-duplicating solely by EventName.

## Integration points
Integrates with perf list, perf stat, and perf record event resolution for Alder Lake systems where virtual-address translation cost is being measured separately on P-core and E-core PMUs.

## Risks
Duplicate EventName values across units are intentional but fragile for tooling that assumes unique names. Page-size-specific masks only exist for a subset of core events, so metric authors must avoid applying them to atom PMUs without checking availability.

## Test/build signals
Validate with JSON parsing, generated pmu-events tables, and perf list on hybrid Alder Lake hardware. Useful runtime smoke tests include requesting DTLB_LOAD_MISSES.WALK_COMPLETED/cpu_core and the cpu_atom variant independently.
