# Research: sources/linux/tools/perf/scripts/python/stackcollapse.py

## Purpose
This script converts perf samples into folded stack format suitable for flame graph tooling: `frame;frame;comm count`.

## Important APIs and Data Structures
`OptionParser` defines formatting options for pid, tid, comm inclusion, Java cleanup, and kernel annotation. `lines` is a `defaultdict(int)` counting each folded stack string. `process_event` contains `tidy_function_name` and stack extraction logic.

## Control Flow
Options are parsed at import time. Each sample handled by `process_event` reads `callchain` entries when present or falls back to the event symbol and DSO. It normalizes symbol names, appends comm/pid/tid if requested, reverses to root-to-leaf order, and increments the folded stack count. `trace_end` prints sorted folded stacks.

## Dependencies
It imports perf Python trace context modules through `PERF_EXEC_PATH` and uses `EventClass`, `Core`, and standard `collections`.

## Integration Points
The integration point is perf's generic `process_event(param_dict)` callback. The output can be redirected to flame graph tools such as stackcollapse/flamegraph consumers.

## Risks
Samples without callchains collapse to a single symbol. Java tidying is intentionally heuristic. Semicolons in symbols are replaced, but other unusual frame text is not escaped. With high-cardinality traces, the `lines` dictionary can grow large.

## Test and Build Signals
No local test exists. Validation is sorted folded output from `perf script report stackcollapse`.
