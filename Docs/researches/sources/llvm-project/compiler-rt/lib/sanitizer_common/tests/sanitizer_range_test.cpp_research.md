# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_range_test.cpp

## Purpose
This parameterized test validates range intersection logic for sanitizer address ranges.

## Important APIs/Data Structures
It uses the `Range` type from `sanitizer_range.h`, a `SanitizerCommon` parameterized fixture, and vectors/tuples of input and expected ranges. `PrintTo` provides readable GoogleTest diagnostics.

## Control Flow
Each parameter supplies two lists of ranges and expected intersections. The test iterates combinations, calls intersection logic, and compares output against expected `Range` values.

## Dependencies
The file depends on `sanitizer_range.h`, sanitizer common helpers, STL tuple/vector/algorithm utilities, and GoogleTest parameterized tests.

## Integration Points
Range operations are used by memory mapping, shadow layout, and diagnostics when sanitizer runtimes reason about address intervals.

## Risks
The reportable behavior is only as broad as the static parameter table. Edge cases around empty, adjacent, or overflow-prone ranges must be represented there to be covered.

## Test/Build Signals
Passing indicates the shared `Range` intersection semantics match the sanitizer_common test matrix.
