# Research: sources/linux/tools/net/ynl/ynltool/json_writer.c

## Purpose

`json_writer.c` implements a small streaming JSON writer used by `ynltool` to emit machine-readable output.

## Important APIs and Data Structures

The private `struct json_writer` stores `FILE *out`, nesting `depth`, `pretty` formatting state, and the separator character. Public functions create/destroy writers, toggle pretty output, reset state, write names, primitive values, name/value fields, and start/end arrays or objects.

## Control Flow

All emitted values pass through separator management. `jsonw_begin()` writes a collection opener and increments depth. `jsonw_end()` asserts a nonzero depth, optionally emits a newline/indent, writes the closer, and marks that a comma is needed before the next sibling. String output escapes common JSON special characters.

## Dependencies

The file depends on standard I/O, booleans, varargs, assertions, allocation, integer format macros, and its header `json_writer.h`.

## Integration Points

`main.c`, `page-pool.c`, and `qstats.c` use the global `json_wtr` to emit JSON mode output and error objects.

## Risks

`jsonw_destroy()` asserts depth is zero, so unbalanced start/end calls abort in debug builds. `jsonw_vprintf_enquote()` wraps formatted text in quotes but does not apply the same escaping as `jsonw_string()`, so formatted strings containing quotes or control characters are risky.

## Test and Build Signals

Good signals are valid JSON from `ynltool --json`, valid pretty output with `--pretty`, no assertion failures on destroy, and parsable output from nested page-pool/qstats commands.
