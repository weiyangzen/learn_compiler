# Research: sources/llvm-project/flang/include/flang/Testing/testing.h

## Purpose
Defines a minimal pass/fail testing API and macros for Flang standalone unit tests.

## Important APIs/Data Structures
Macros `TEST`, `MATCH`, and `COMPARE` capture file, line, expression text, and values. `Complete()` returns `EXIT_SUCCESS` or `EXIT_FAILURE`. Internal APIs return an optional printf-style `FailureDetailPrinter` for extra diagnostic details.

## Control Flow
Each macro calls a corresponding `testing::Test`, `Match`, or `Compare` function. Tests usually finish by returning `testing::Complete()`, which aggregates failure state.

## Dependencies
Depends on standard integer and string headers.

## Integration Points
Used by small Flang tests that do not use a larger testing framework. It supports integer and string comparison diagnostics.

## Risks
The detail printer is a variadic C-style function pointer, so format-string correctness is on the caller. The API is intentionally small and may not cover richer assertions.

## Test/Build Signals
Build coverage comes from test binaries. A useful self-signal is that failing `TEST`, `MATCH`, or `COMPARE` increments the failure count and causes `Complete()` to fail.
