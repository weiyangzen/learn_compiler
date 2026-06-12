# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cache.json

## Purpose
This file defines Granite Rapids uncore cache and home-agent PMU events for perf. It focuses on CHA and CHACMS units, including clock ticks, directory lookup and update behavior, LLC lookups and victims, snoop-filter activity, request classes, TOR inserts and occupancy, CXL-related TOR classifications, and distress or throttling signals.

The file contains 368 event records. These are package-scoped uncore events rather than per-core events, and they expose cache-coherency and home-agent traffic that is not visible from core pipeline counters alone.

## Important APIs/data structures
The top-level structure is a JSON array of perf pmu-events records. Important fields are:

- `EventName`: uncore alias, primarily under `UNC_CHA_*` with a small `UNC_CHACMS_*` subset.
- `Unit`: the uncore PMU unit, either `CHA` or `CHACMS`.
- `PerPkg`: set to `1`, indicating package-scoped events.
- `EventCode` and `UMask`: hardware selector and subevent mask.
- `Counter`: allowed uncore counters, generally `0,1,2,3`.
- `PortMask`: present on selected events where the uncore unit supports port-style filtering or requires an explicit zero mask.
- `Experimental`: present on 159 entries, mostly for complex CHA lookup and TOR classifications.
- `PublicDescription` and `BriefDescription`: user-facing descriptions.

Important event families are `UNC_CHA_LLC_LOOKUP` with 27 entries, `UNC_CHA_LLC_VICTIMS` with 15, `UNC_CHA_REMOTE_SF` with 12, `UNC_CHA_REQUESTS` with 9, `UNC_CHA_TOR_INSERTS` with 142, and `UNC_CHA_TOR_OCCUPANCY` with 137. The two TOR families dominate the file and share many suffixes to distinguish IA, IO, CXL, local, remote, hit, miss, DDR, PMM, and request-type dimensions.

## Control flow
There is no executable control flow in this JSON file. The effective flow is:

1. Perf's pmu-events build tooling parses the event array.
2. Generated tables associate each `EventName` with a Granite Rapids uncore PMU unit, package scope, counters, event code, and mask.
3. At runtime, perf resolves a selected alias and opens the corresponding CHA or CHACMS PMU instance.
4. Perf programs the uncore counter with the event selector and mask, optionally including port mask metadata.
5. Counts are aggregated or reported with package-level semantics.

The data itself has a taxonomy-style flow. Clock and distress events establish baseline unit activity, request and lookup events describe traffic entering CHA logic, LLC and snoop-filter events describe cache-state interactions, and TOR insert/occupancy events describe transaction queue pressure and classification.

## Dependencies
This file depends on Linux perf support for Granite Rapids uncore PMUs and the pmu-events JSON schema. Perf must understand `Unit`, `PerPkg`, `Counter`, `EventCode`, `UMask`, `PortMask`, and `Experimental` fields for uncore events.

The semantics depend on Intel CHA/CHACMS hardware definitions. Several entries encode non-obvious filter combinations in large `UMask` values, especially `UNC_CHA_LLC_LOOKUP.*`, where descriptions note a non-standard filtering equation and the need to set particular state-selection bits. Those masks are hardware contracts, not derivable from the JSON alone.

## Integration points
The primary integration point is the generated Granite Rapids uncore event database used by `perf list` and `perf stat`. Users can select names such as `UNC_CHA_LLC_LOOKUP.DATA_READ_MISS`, `UNC_CHA_TOR_INSERTS.IA_MISS_DRD_LOCAL_DDR`, or `UNC_CHA_TOR_OCCUPANCY.CXL_MISS_WIL` to inspect package-level cache and home-agent behavior.

The file integrates with other Granite Rapids PMU tables by supplying the CHA perspective. Core pipeline events show stalls and uop behavior, while these uncore events can explain whether those stalls correlate with LLC misses, remote homing, CXL accesses, snoop-filter activity, or TOR occupancy.

The CXL-related TOR entries connect this cache file to the separate `uncore-cxl.json` file. `uncore-cache.json` classifies CXL-visible transactions at the CHA/TOR level, while `uncore-cxl.json` exposes CXL block-level clock and buffer insert events.

## Risks
The most significant risk is mask complexity. Many CHA lookup and TOR entries encode detailed traffic filters in `UMask`; a single wrong bit can silently change the counted request class.

The file has 159 `Experimental` entries. These may be less stable, less validated, or more likely to change than mature events. Automation should avoid assuming long-term compatibility for experimental aliases.

The `UNC_CHA_TOR_INSERTS` and `UNC_CHA_TOR_OCCUPANCY` families repeat nearly identical suffix sets. That repetition is useful but error-prone: insert and occupancy variants must keep parallel names, masks, descriptions, and event codes aligned.

Some descriptions are terse or generic, especially where names already carry the classification. Users may need hardware documentation to interpret DDR, PMM, CXL access, local/remote, IA/IO, and hit/miss suffix combinations correctly.

## Test/build signals
Useful validation signals are:

- The file parses as a JSON array with 368 unique event names.
- `Unit` values are limited to `CHA` and `CHACMS`.
- All records are package-scoped with `PerPkg`.
- Family counts remain coherent: 27 `UNC_CHA_LLC_LOOKUP`, 15 `UNC_CHA_LLC_VICTIMS`, 142 `UNC_CHA_TOR_INSERTS`, and 137 `UNC_CHA_TOR_OCCUPANCY` entries.
- The file has 277 records with `PublicDescription` and 159 records marked `Experimental`.
- Perf pmu-events generation should complete, and `perf list` on Granite Rapids should expose `UNC_CHA_*` and `UNC_CHACMS_*` aliases.

There are no local unit tests. The practical validation path is JSON/schema checking, generated perf table inspection, and runtime scheduling of representative CHA/CHACMS events on matching hardware.
