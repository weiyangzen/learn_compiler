# Research: sources/linux/tools/perf/tests/demangle-ocaml-test.c

## Purpose
This test verifies OCaml symbol demangling, including the expected no-demangle result for ordinary names.

## Important APIs and Data Structures
The test table maps mangled OCaml symbol names to expected demangled strings or `NULL`. It uses `dso__demangle_sym`.

## Control flow
`test__demangle_ocaml` demangles each case and treats mismatched nullness or string content as failure, then frees any returned buffer.

## Dependencies
It depends on perf symbol demangling, test macros, and debug logging.

## Integration points
Registered as `DEFINE_SUITE("Demangle OCaml", demangle_ocaml)`.

## Risks
Coverage is limited to a small set of OCaml encodings. Expected `NULL` for `"main"` is part of the contract and can catch over-eager demangling.

## Test and Build Signals
Runtime signal is `perf test "Demangle OCaml"` returning `Ok`.
