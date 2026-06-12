# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_flags_test.cpp

## Purpose
This unit test verifies sanitizer flag parsing for primitive runtime options and common sanitizer configuration fields.

## Important APIs/Data Structures
The key structures are `FlagParser`, `CommonFlags`, and registered flag storage variables. It uses `RegisterFlag`, `RegisterCommonFlags`, `ParseString`, `ReportUnrecognizedFlags`, and `SetDefaults`. It also validates `HandleSignalMode` enum parsing.

## Control Flow
Generic `TestFlag` helpers register one flag, parse a string, compare the final value, and reset unrecognized state. Dedicated tests cover boolean values, signal handler modes, signed integers, saturated 64-bit integers, strings, multi-flag separators, suffix-overlapping names, and partial mutation of `CommonFlags`.

## Dependencies
The file depends on sanitizer flag/parser headers, sanitizer internal libc helpers such as `internal_strcmp`, the internal allocator header, and GoogleTest death tests.

## Integration Points
Flag parsing is used by sanitizer environment variables and runtime options. These tests check the same string grammar used by ASan, TSan, MSan, and shared sanitizer components.

## Risks
Death-test expectations are tied to exact diagnostic substrings. Global unrecognized-flag state must be reset after each helper or later tests can observe stale parser state.

## Test/Build Signals
Passing signals that option registration, parsing separators, quoting, validation errors, and common flag defaults work in the sanitizer unit-test binary.
