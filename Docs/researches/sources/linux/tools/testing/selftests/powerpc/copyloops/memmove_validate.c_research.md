# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/memmove_validate.c

## Purpose
Validates the tested memmove implementation over overlapping source and destination regions.

## Important APIs/Data Structures
Declares `TEST_MEMMOVE`, buffer sizing constants, `testcase_run`, and `main`; uses `assert`, malloc, memset, and memcmp-style checks.

## Control Flow
The validator allocates a large buffer, iterates source/destination offsets and sizes, compares tested memmove results with expected byte layout, and reports through `test_harness`.

## Dependencies
Depends on the selected assembly memmove/memcpy symbols, `utils.h`, and standard memory allocation/string APIs.

## Integration Points
Linked by the copyloops Makefile into `memmove_64` with `mem_64.S`, `memcpy_64.S`, and stubs.

## Risks
Overlap cases are easy to under-cover; the validator mitigates this with broad offset sweeps but still depends on correct expected-buffer construction.

## Test/Build Signals
Pass is harness success for `memmove_64`; assertion or comparison failures identify overlap corruption.
