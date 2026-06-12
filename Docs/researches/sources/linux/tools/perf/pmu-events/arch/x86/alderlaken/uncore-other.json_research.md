# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/uncore-other.json

## Purpose
Defines the Alder Lake-N uncore socket clock event UNC_CLOCK.SOCKET for Unit=CLOCK.

## Important APIs/data structures
The top-level structure is a JSON array with 1 entries. 1 entries define raw PMU aliases with `EventName`; representative names include `UNC_CLOCK.SOCKET`. The file uses explicit PMU `Unit` values: `CLOCK`. Observed fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `Unit`.

## Control flow
Perf loads the single alias and programs the CLOCK uncore PMU when the event is requested. It can be used as a time or normalization reference for package-level uncore analysis.

## Dependencies
Depends on the CLOCK uncore PMU unit being present for the matched platform.

## Integration points
Complements ARB and iMC uncore files by providing a socket-level clock counter rather than traffic-specific events.

## Risks
Single-event files are easy to omit from generation tests. Scope is socket/package-level, so it should not be treated as a per-core cycle counter.

## Test/build signals
Validate JSON and Unit=CLOCK preservation. Runtime smoke testing is perf list plus perf stat on UNC_CLOCK.SOCKET on Alder Lake-N hardware.
