# Research: sources/gcc/libgo/runtime/go-fieldtrack.c

## Purpose
This file implements libgo’s low-tech field-tracking mechanism for struct fields tagged `go:"track"`.

## Important APIs/Data Structures
The notable entry points are the no-op marker `__go_fieldtrack` and the exported runtime collector `runtime_Fieldtrack`. The latter scans static data for strings of the form `fieldtrack "package.type.field"` and inserts them into a `map[string]bool` using the weakly linked `map_string_bool` type descriptor and `mapassign`.

## Control Flow
`__go_fieldtrack` intentionally does nothing at runtime; it exists so the compiler emits marker strings. `runtime_Fieldtrack` locates a data-section range using linker symbols like `__data_start`, `__edata`, and `__bss_start`, scans for the `fieldtrack ` prefix, extracts quoted field names, and inserts them into the caller-provided map if the string contains no embedded NUL byte.

## Dependencies
It depends on linker-provided section boundary symbols, runtime string/map primitives, and the compiler emitting the marker strings in a discoverable data section.

## Integration Points
This is a compiler/runtime feature hook for data-analysis tooling rather than an ordinary runtime service. The Go side can request the tracked-field set through `runtime.Fieldtrack` and receive it as a normal Go map.

## Risks
The comment calls it a horrible hack for a reason: it relies on scanning raw data sections and on linker/compiler behavior that is not formally robust. Small changes in section layout or string emission could make it silently miss tracked fields.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
