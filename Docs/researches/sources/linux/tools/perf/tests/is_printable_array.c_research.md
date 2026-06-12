# Research: sources/linux/tools/perf/tests/is_printable_array.c

## Purpose
This file tests `is_printable_array()`, a helper that determines whether a byte buffer is a printable C-style string array.

## Important APIs/data structures
The only tested API is `is_printable_array()` from `print_binary.h`. The test table holds a buffer pointer, length, and expected boolean-like return value.

## Control flow
`test__is_printable_array()` defines printable string cases, missing-NUL cases, empty-string cases, `NULL`, and buffers containing control byte `4`. It loops over the table and fails on the first mismatch.

## Dependencies
It depends on perf's test harness and binary-printing helper. There are no kernel, filesystem, or architecture dependencies.

## Integration points
The suite is registered as `DEFINE_SUITE("is_printable_array", is_printable_array)`. It protects formatting paths that decide whether binary data can be displayed as printable text.

## Risks
The expected behavior treats `"krava"` with `sizeof("krava") - 1` as not printable because the terminating NUL is not included. Any helper semantic change around NUL termination will affect this test.

## Test/build signals
The test returns `TEST_OK` only if all table entries match; failure prints the failing table index.
