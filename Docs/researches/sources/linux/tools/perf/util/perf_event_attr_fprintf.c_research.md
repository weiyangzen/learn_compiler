# Research: sources/linux/tools/perf/util/perf_event_attr_fprintf.c

## Purpose
`perf_event_attr_fprintf.c` renders a `struct perf_event_attr` into readable attribute/value lines for perf diagnostics, debug output, and event display paths.

## Important APIs/Data Structures
- `perf_event_attr__fprintf()` is the exported formatter. It accepts a `FILE *`, a `perf_event_attr`, a callback of type `attr__fprintf_f`, and private callback state.
- `struct bit_names` maps perf bit masks to printable names for sample type, branch sample type, and read format fields.
- Helper stringifiers translate perf type IDs, hardware event IDs, cache tuple fields, software IDs, tracepoint IDs, and PMU raw config names.
- `PRINT_ATTRn` and `PRINT_ATTRf` centralize "print only if forced or nonzero" behavior.

## Control Flow
`perf_event_attr__fprintf()` first resolves the owning PMU from `attr->type`, with a fallback for extended hardware/cache types stored in the high config bits. It then prints mandatory `type` and `config`, followed by selected union fields and nonzero boolean or numeric fields. Each field is converted into a temporary buffer by a field-specific helper and emitted through the caller-supplied callback.

## Dependencies
- Linux perf ABI definitions from `linux/perf_event.h`.
- Perf PMU lookup helpers from `util/pmu.h` and `util/pmus.h`.
- Tracepoint name lookup through `tracepoint_id_to_name()`.
- `evsel_fprintf.h` for the callback type and `scnprintf()`/formatting utilities from kernel-style headers.

## Integration Points
- Used by perf code that needs a structured dump of `perf_event_attr` without embedding formatting policy in the caller.
- Integrates with PMU metadata so raw configs can be shown as `pmu/event/` or named aliases where possible.
- Handles tracepoint IDs by querying trace-event infrastructure.

## Risks
- Bit-name tables must be kept aligned with new kernel `PERF_SAMPLE_*`, branch, and read-format bits; unknown bits are silently omitted in the symbolic string.
- Extended PMU type decoding depends on `PERF_PMU_TYPE_SHIFT` conventions and may be misleading if attr config is malformed.
- The bit printer does not reduce remaining buffer size after each `scnprintf()` call, so extremely long future names could truncate or mis-position output.

## Test/Build Signals
- Build requires the perf util PMU and trace-event objects.
- Useful runtime signals are `perf evlist -v`, debug dumps, or tests comparing attr dumps for hardware, software, tracepoint, cache, raw, and breakpoint events.
- Coverage should include unknown config values and PMU-backed raw events to validate fallback formatting.
