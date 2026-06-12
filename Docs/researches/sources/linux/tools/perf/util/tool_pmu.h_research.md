# Research: sources/linux/tools/perf/util/tool_pmu.h

## Purpose
Declares tool PMU event identifiers and helpers for recognizing, opening, reading, and enumerating synthetic tool events.

## Important APIs/Data Structures
- Primary symbols visible in this file: evsel, perf_thread_map, print_callbacks, tool_pmu_event, perf_cpu_map, perf_pmu, tool_pmu__str_to_event(), tool_pmu__skip_event(), tool_pmu__num_skip_events(), tool_pmu__read_event(), tool_pmu__cpu_slots_per_cycle(), perf_pmu__is_tool(), evsel__is_tool(), evsel__tool_event(), evsel__tool_pmu_prepare_open(), evsel__tool_pmu_open(), evsel__tool_pmu_read().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
PMU setup converts strings to enum values; evsel open/read calls route through tool_pmu helpers when evsel__is_tool is true.

## Dependencies
- Direct includes observed in the file: "pmu.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Connects PMU discovery, evsel, stat config, counts, and architecture-specific helpers.

## Risks
Enum order must stay aligned with event names and config values stored in evsel attr.config.

## Test/Build Signals
- Validate string-to-event round trips, skipped events on unsupported architectures, and read paths for every enum entry.
- Review build matrix coverage because this file contains preprocessor-gated paths.
