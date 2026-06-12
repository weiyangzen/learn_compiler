# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` defines Tiger Lake uncore interconnect events for the ARB unit. The events describe coherent request tracking and occupancy in the arbitration/interconnect path, including all coherent traffic, read/data-read traffic, and deprecated aliases retained for compatibility.

## Important APIs/Data Structures

The file is an array of 11 perf event descriptors. Common fields are:

- `EventName`: public event name, for example `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_REQUESTS.RD`, `UNC_ARB_TRK_OCCUPANCY.ALL`, and `UNC_ARB_REQ_TRK_OCCUPANCY.DRD`.
- `EventCode` and `UMask`: hardware selector values. Request events use `0x81`, occupancy events use `0x80` or `0x85`, and coherent tracker requests use `0x84`.
- `Counter`: allowed uncore counter slots, either `0` or `0,1`.
- `Unit`: always `ARB`, identifying the uncore arbitration PMU.
- `PerPkg`: always `1`, indicating package-scoped counting.
- `Experimental`: marks 8 entries whose behavior is less stable or more model-specific.
- `Deprecated`: marks 2 compatibility names: `UNC_ARB_DAT_REQUESTS.RD` and `UNC_ARB_IFA_OCCUPANCY.ALL`.

## Control Flow

Perf treats each entry as a selectable uncore PMU event. When a user requests an `UNC_ARB_*` name, the event table maps it to the ARB PMU, applies the event code, umask, and counter restrictions, and opens a package-level counter. Occupancy events count cycles or accumulated occupancy while request events count allocations/requests. Deprecated entries point users toward newer request-tracker or occupancy names but still preserve old event spellings.

## Dependencies

The descriptors depend on Tiger Lake exposing an `ARB` uncore PMU with counters matching the `Counter` field. They also depend on perf's uncore event parser understanding `PerPkg`, `Experimental`, and `Deprecated` metadata. No metric expressions are present in this file, but Tiger Lake metrics can depend on these uncore event names indirectly.

## Integration Points

These events integrate with `perf list` as Tiger Lake uncore interconnect events and with `perf stat` or record-like workflows that monitor coherent-request traffic. They complement `uncore-memory.json`, which describes memory controller free-running counters, and `uncore-other.json`, which exposes the fixed uncore clock counter. The deprecated aliases are integration points for older scripts that still request pre-rename event names.

## Risks

The file has several aliases with overlapping event code and umask values, so documentation and display names must stay clear to prevent double-counting or mistaken comparisons. Experimental events may have less robust semantics across steppings or firmware configurations. Counter restrictions are narrow for occupancy events, so grouping these events with other ARB counters can fail or force multiplexing. Deprecated entries should not be removed without considering user scripts.

## Test/Build Signals

Validation signals include JSON parsing success, generated perf event tables containing exactly the 11 `UNC_ARB_*` names, `Deprecated` and `Experimental` metadata surviving generation, and `perf list` showing the ARB unit events. On Tiger Lake hardware, `perf stat -e` smoke tests should verify that representative request and occupancy events open on the package PMU and respect counter-slot limits.
