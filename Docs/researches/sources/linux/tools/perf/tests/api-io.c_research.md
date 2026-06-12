# Research: sources/linux/tools/perf/tests/api-io.c

## Purpose
This perf test validates the buffered `api/io.h` helpers for character, hexadecimal, decimal, and line reading.

## Important APIs and Data Structures
The file uses `struct io`, `io__init`, `io__get_char`, `io__get_hex`, `io__get_dec`, and `io__getline`. Local helpers create temporary files, initialize test IO buffers, and clean resources. Assertion macros record failures without immediately aborting each subcase.

## Control flow
`test__api_io` runs four subtests. Character tests iterate several buffer sizes and strings. Hex and decimal tests feed edge cases including delimiters, invalid starts, prefixes, and overflow-like long inputs. Line testing verifies `io__getline` across a buffer boundary.

## Dependencies
It depends on libc file APIs, `/tmp`, `api/io.h`, `linux/zalloc.h`, perf test macros, and debug logging.

## Integration points
`DEFINE_SUITE("Test api io", api_io)` registers the test with the perf test harness through `builtin-test.c`.

## Risks
Temporary files use a fixed `/tmp/perf-test-XXXXXX` template. Some setup failure paths must unlink files and close descriptors correctly. Tests assume exact return conventions: `-1` EOF and `-2` parse failure.

## Test and Build Signals
Build signal is successful compilation into perf tests. Runtime signal is `perf test "Test api io"` returning `Ok`.
