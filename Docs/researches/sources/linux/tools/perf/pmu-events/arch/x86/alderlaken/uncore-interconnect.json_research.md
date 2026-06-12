# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/uncore-interconnect.json

## Purpose
Defines 11 Alder Lake-N uncore interconnect events for the ARB unit, including coherence tracker requests, data/request occupancies, demand-read request tracking, and traffic class requests.

## Important APIs/data structures
The top-level structure is a JSON array with 11 entries. 11 entries define raw PMU aliases with `EventName`; representative names include `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_DAT_OCCUPANCY.ALL`, `UNC_ARB_DAT_OCCUPANCY.RD`, `UNC_ARB_DAT_REQUESTS.RD`, `UNC_ARB_IFA_OCCUPANCY.ALL`, `UNC_ARB_REQ_TRK_OCCUPANCY.DRD`, `UNC_ARB_REQ_TRK_REQUEST.DRD`, `UNC_ARB_TRK_OCCUPANCY.ALL`. The file uses explicit PMU `Unit` values: `ARB`. Observed fields are `BriefDescription`, `Counter`, `Deprecated`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `UMask`, `Unit`.

## Control flow
Perf loads these as uncore aliases with Unit=ARB. At runtime they are scheduled on the ARB uncore PMU rather than the core PMU.

## Dependencies
Depends on Alder Lake-N uncore ARB PMU availability and unit naming. Event names use UNC_ARB_* prefixes and mostly track occupancy or request counts.

## Integration points
Integrates with perf uncore monitoring for fabric/interconnect pressure, complementing iMC memory-controller events in uncore-memory.json.

## Risks
Uncore counters may be package-scoped and can have different multiplexing and privilege behavior from core counters. Occupancy events are not equivalent to request count events.

## Test/build signals
Build validation should preserve Unit=ARB. Runtime smoke tests should use perf list uncore ARB aliases and perf stat on UNC_ARB_* events on matching hardware.
