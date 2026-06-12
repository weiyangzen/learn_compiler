# Research: sources/llvm-project/compiler-rt/lib/orc/tests/unit/common.cpp

## Purpose

`tests/unit/common.cpp` provides the unit-test implementation of the runtime error logging hook. It satisfies the `__orc_rt_log_error` symbol required by ORC runtime code under test.

## Important APIs and Data Structures

The single exported C function is `__orc_rt_log_error(const char *ErrMsg)`.

## Control Flow

When a runtime component under test logs an error, this function writes the message plus a newline to `stderr` using `fprintf`.

## Dependencies

The file depends on C stdio. It is listed in `UNITTEST_SOURCES` so the test binary has a concrete logger definition.

## Integration Points

`common.h` declares `__orc_rt_log_error` as a required runtime hook. Unit tests link this file to avoid unresolved symbols and to make logged errors visible during test failures.

## Risks

The logger is minimal and assumes `ErrMsg` is non-null. It does not add the `orc runtime error:` prefix used by `log_error_to_stderr.cpp`, so unit-test diagnostics differ slightly from that helper. Output can interleave in concurrent tests.

## Test and Build Signals

Build signals are no unresolved `__orc_rt_log_error` symbol in `OrcUnitTest`. Runtime signals are stderr lines when tested code emits errors.
