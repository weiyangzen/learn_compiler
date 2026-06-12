# Research: sources/linux/tools/perf/util/data-convert-json.c

## Purpose
`data-convert-json.c` implements perf.data to JSON conversion. It emits a top-level metadata header object and a `samples` array with timestamps, thread identity, CPU, comm, callchain symbols/DSOs, and optional tracepoint raw fields.

## Important APIs/Data Structures
- `struct convert_json` embeds `struct perf_tool`, output `FILE *`, comma-state flag, optional time ranges, and counters.
- Entry point `bt_convert__perf2json()` opens the output file, creates a perf session, initializes symbols, writes JSON headers, processes samples, and prints conversion statistics.
- JSON helpers `output_json_string()`, delimiter/format/key functions, `output_headers()`, and `output_sample_callchain_entry()` centralize escaping and structure emission.
- `process_sample_event()` resolves each sample through perf machine/thread/symbol APIs and emits one JSON object.

## Control Flow
The converter initializes an ordered perf tool with sample, mmap, comm, fork, exit, build-id, id-index, auxtrace, feature, attr, and related callbacks. It rejects JSON `--all` and `--tod`, opens the output with overwrite controlled by `opts->force`, creates the perf session, initializes symbols, and parses optional time ranges.

It writes `{`, a JSON version, headers derived from the perf header/env/file stat, then starts `samples`. During `perf_session__process_events()`, samples are filtered by time range, resolved with `machine__resolve()`, and appended with proper comma handling. Callchain entries are resolved using context markers and `thread__find_symbol()`. After processing, it closes the JSON structure and reports counts.

## Dependencies
- Perf session, data, header/env, evlist/evsel, machine, thread, map, DSO, symbol, auxtrace, tool, and time-utils APIs.
- Optional libtraceevent support for printing raw tracepoint fields.
- Standard file APIs for output creation and input file mtime.

## Integration Points
- Declared in `data-convert.h` as `bt_convert__perf2json()`.
- Used by perf data convert command paths for JSON output.
- Coexists with normal perf event processing callbacks so that maps, comms, symbols, and auxtrace metadata are available before samples are emitted.

## Risks
- JSON support explicitly lacks `--all` and `--tod`; callers must handle those errors.
- `perf_session__process_events()` return value is not used to alter the final success path after output begins, so processing errors need careful review.
- Manual JSON writing relies on strict comma/indent state; future fields must preserve valid JSON.
- Tracepoint field strings come from `tep_print_field()` and may need escaping, which the helper handles, but field availability depends on libtraceevent and tracing data.

## Test/Build Signals
- Build with and without `HAVE_LIBTRACEEVENT` to cover tracepoint-field emission and the reduced path.
- Convert samples with callchains, unresolved symbols, CPU-present and CPU-absent sample types, and time filters.
- Validate output with a JSON parser and compare summary sample counts with expected processed/skipped events.
