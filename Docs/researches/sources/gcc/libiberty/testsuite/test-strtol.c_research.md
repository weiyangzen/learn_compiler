# Research: sources/gcc/libiberty/testsuite/test-strtol.c

## Purpose
Provides table-driven regression coverage for the `strtol`, `strtoll`, `strtoul`, and `strtoull` compatibility implementations.

## Important APIs/Data Structures
Important types are `enum conversion_fun`, the `integer_type` typedef, and `struct test_data_t`. Core routines are `run_tests` and `main`. The `test_data[]` table encodes input string, base, expected numeric result, and expected `errno`.

## Control Flow
`run_tests` loops over the table, resets `errno`, dispatches to the selected conversion function, snapshots `errno`, and compares both the returned integer and the saved `errno` against the expected values. It prints a per-case `PASS` or `FAIL` line and returns the total number of failing cases; `main` exits nonzero if any test failed.

## Dependencies
Includes `config.h`, `libiberty.h`, stdio/errno/stdlib/string/unistd headers, and the conversion functions under test.

## Integration Points
The testsuite Makefile runs this binary in `check-strtol`. The test matrix covers base autodetection, hexadecimal parsing, signed limits, unsigned limits, and architecture-width-dependent overflow cases.

## Risks
The suite does not inspect `endptr` behavior, so parser boundary bugs could slip through. Coverage is intentionally numerical and width-driven rather than exhaustive over malformed input strings.

## Test/Build Signals
Strong build signal: `testsuite/Makefile.in` explicitly compiles and runs `test-strtol`, and the source contains size-guarded expectations for both `long` and `long long`.
