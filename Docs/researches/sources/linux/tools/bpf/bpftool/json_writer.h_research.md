# Research: sources/linux/tools/bpf/bpftool/json_writer.h

## Purpose
`json_writer.h` declares bpftool's opaque streaming JSON writer interface. It exposes lifecycle, formatting, scalar, field, and collection functions while hiding the writer state defined in `json_writer.c`.

## Important APIs/Data Structures
- `typedef struct json_writer json_writer_t;` is opaque to callers.
- Lifecycle declarations: `jsonw_new()`, `jsonw_destroy()`, `jsonw_pretty()`, and `jsonw_reset()`.
- Name/value declarations: `jsonw_name()`, `jsonw_vprintf_enquote()`, `jsonw_printf()`, `jsonw_string()`, `jsonw_bool()`, numeric writers, and `jsonw_null()`.
- Field helpers: `jsonw_string_field()`, `jsonw_bool_field()`, `jsonw_uint_field()`, `jsonw_int_field()`, `jsonw_null_field()`, and variants for floats/shorts/long long values.
- Collection helpers: `jsonw_start_object()`, `jsonw_end_object()`, `jsonw_start_array()`, and `jsonw_end_array()`.
- `jsonw_err_handler_fn` is declared as an override hook type but no setter is provided in this header.

## Control Flow
Callers create a writer for an output stream, optionally enable pretty output, then emit JSON by alternating names and values inside objects or by writing values inside arrays. The header's API shape encourages simple streaming: callers do not need to retain a tree, and `jsonw_destroy()` finalizes output after all containers are closed.

## Dependencies
The header includes standard boolean, integer, variadic, and stdio types plus `linux/compiler.h` for `__printf` attributes. It has no dependency on bpftool's `main.h`, making it reusable by all command files.

## Integration Points
`main.h` includes this header and exposes global `json_writer_t *json_wtr`. All listed command files that emit JSON depend on these declarations. `json_writer.c` is the implementation counterpart and must remain ABI/API-compatible with this header.

## Risks
The interface permits raw formatted JSON through `jsonw_printf()`, which can bypass escaping and type safety. The `jsonw_vprintf_enquote()` declaration looks like a safe string writer but implementation details matter for escaping. Because the writer is opaque, misuse is primarily structural and only detected at runtime by the implementation.

## Test/Build Signals
Build signals include successful inclusion from C files using `__printf` attributes and no incomplete-type misuse. Runtime signals are valid JSON output across commands, correct pretty formatting with `-p`, and clean finalization without depth assertions in `jsonw_destroy()`.
