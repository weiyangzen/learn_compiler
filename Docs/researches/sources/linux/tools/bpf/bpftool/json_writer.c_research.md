# Research: sources/linux/tools/bpf/bpftool/json_writer.c

## Purpose
`json_writer.c` implements a small streaming JSON writer used by bpftool to produce syntactically valid JSON without each caller managing commas and nesting. It supports compact and pretty output modes.

## Important APIs/Data Structures
- `struct json_writer` stores `FILE *out`, nesting `depth`, `pretty` mode, and the current separator `sep`.
- Lifecycle APIs: `jsonw_new()`, `jsonw_destroy()`, `jsonw_pretty()`, and `jsonw_reset()`.
- Structure APIs: `jsonw_name()`, `jsonw_start_object()`, `jsonw_end_object()`, `jsonw_start_array()`, and `jsonw_end_array()`.
- Value APIs: `jsonw_string()`, `jsonw_bool()`, `jsonw_null()`, `jsonw_uint()`, `jsonw_int()`, `jsonw_hu()`, `jsonw_lluint()`, `jsonw_printf()`, `jsonw_vprintf_enquote()`, and `jsonw_float_fmt()`.
- Field convenience APIs combine `jsonw_name()` with scalar value writers.

## Control Flow
Writers are created around a caller-owned `FILE *`. Each new value calls `jsonw_eor()` to emit a comma if the current container already has entries, then sets the separator for following entries. Object property names are emitted by `jsonw_name()`, which handles indentation, quotes the name, writes a colon, and clears the separator so the next value is associated with the name. Container start/end helpers adjust depth and separator state. Destroy asserts balanced nesting, appends a newline, flushes, frees, and nulls the caller's pointer.

## Dependencies
The implementation uses only libc formatting/allocation/assertion APIs plus `json_writer.h`. It relies on callers to respect JSON structure ordering; assertions catch some misuse in debug builds but do not recover.

## Integration Points
`main.c` owns the global `json_wtr` and toggles pretty mode for `-j/-p`. Command files call these APIs directly to build JSON output. `p_err()` in `common.c` also uses the writer to emit structured error objects.

## Risks
`jsonw_puts()` escapes common C control characters but does not implement Unicode escaping or generic escaping for all control bytes below 0x20. `jsonw_vprintf_enquote()` wraps formatted output in quotes without escaping embedded quotes or backslashes from the formatted content. `jsonw_printf()` can emit arbitrary raw JSON, so callers must supply valid fragments. Structural misuse can produce invalid JSON if assertions are disabled.

## Test/Build Signals
Build signals are straightforward C compilation with the header. Runtime validation should cover nested objects/arrays, pretty and compact modes, empty containers, string escaping, reset after a completed document, and JSON mode outputs from `bpftool version`, `feature`, `map`, and `link` passing a JSON parser.
