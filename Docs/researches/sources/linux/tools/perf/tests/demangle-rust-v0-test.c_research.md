# Research: sources/linux/tools/perf/tests/demangle-rust-v0-test.c

## Purpose
This test verifies Rust v0 symbol demangling for functions, inherent impls, trait impls, closures, const generics, arrays, statics, and nested paths.

## Important APIs and Data Structures
The test is a table-driven use of `dso__demangle_sym(NULL, 0, mangled)` with expected Rust-style paths.

## Control flow
`test__demangle_rust` iterates all cases, demangles, compares strings, logs failures, frees output buffers, and returns aggregate status.

## Dependencies
It depends on perf's Rust demangler in the symbol subsystem and standard allocation/string functions.

## Integration points
Registered as `DEFINE_SUITE("Demangle Rust", demangle_rust)`.

## Risks
The file license is Apache-2.0 OR MIT, unlike most GPL perf tests. Missing demangle output is logged but does not directly set `ret` in the null branch, so failure semantics depend on expected non-null coverage review.

## Test and Build Signals
Runtime signal is `perf test "Demangle Rust"` returning `Ok`.
