# Research: sources/linux/tools/perf/util/demangle-ocaml.h

## Purpose
`demangle-ocaml.h` declares perf's OCaml demangling entry point.

## Important APIs/Data Structures
- `char *ocaml_demangle_sym(const char *str);` returns a caller-owned demangled string or `NULL` when the input is not recognized as an OCaml mangled symbol.

## Control Flow
The header has no runtime flow. Callers invoke the function and fall back to the original symbol on `NULL`.

## Dependencies
- No additional includes or types are required by the declaration.

## Integration Points
- Included by `demangle-ocaml.c` and perf symbol display code.
- Part of the language demangler family with C++ and Java helpers.

## Risks
- Caller ownership of returned memory must be respected.
- The interface intentionally exposes no flags, so future formatting options would require API expansion.

## Test/Build Signals
- Compile callers and run OCaml demangler cases for recognized and unrecognized symbols.
