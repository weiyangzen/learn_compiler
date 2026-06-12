# Research: sources/linux/tools/perf/pmu-events/make_legacy_cache.py

## Purpose
`make_legacy_cache.py` generates JSON event aliases for legacy perf hardware cache events. It maps cache IDs, operations, and result types into `LegacyCacheCode` values.

## Important APIs and Data Structures
The main data tables are `hw_cache_id`, `hw_cache_op`, and `hw_cache_result`, mirroring perf cache enum encodings. `add_event()` creates event dictionaries containing `EventName`, `BriefDescription`, `LegacyCacheCode`, and optional `Deprecated`.

## Control Flow
The script iterates every cache name, supported operation, and result alias. It emits direct cache read aliases, operation aliases, operation/result aliases, and result-only aliases. It skips names that conflict with higher-priority hardware events and marks alternate spellings or confusing L2 aliases deprecated.

## Dependencies
Only Python `json` is imported. Semantically, the script depends on Linux perf legacy cache event bit layout: cache ID in low bits, operation shifted by 8, and result shifted by 16.

## Integration Points
The output JSON is suitable input for the PMU events pipeline and eventually `jevents.py`, allowing legacy cache events to appear alongside JSON-defined PMU aliases.

## Risks
The generated aliases are broad compatibility shims, so naming choices can conflict with real PMU events. L2 aliases are deliberately deprecated because "LLC" may mean L3 on many systems. Any kernel enum layout change would require updates here.

## Test and Build Signals
Run the script and validate JSON syntax. Downstream signals are `jevents.py` accepting the output and perf resolving legacy cache aliases consistently with kernel perf event encodings.
