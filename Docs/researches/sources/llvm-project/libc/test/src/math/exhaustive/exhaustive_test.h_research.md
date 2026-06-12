# Research: sources/llvm-project/libc/test/src/math/exhaustive/exhaustive_test.h

## Purpose
Defines the reusable threaded exhaustive-test harness for LLVM libc math functions. It provides generic unary and binary MPFR checkers and a range runner that splits bit-pattern intervals across hardware threads.

## Important APIs/Data Structures
- `UnaryOp` and `BinaryOp` are function pointer aliases for single-input and two-input math functions.
- `UnaryOpChecker` and `BinaryOpChecker` convert storage values to floating-point inputs and compare results against an `mpfr::Operation`.
- `LlvmLibcExhaustiveMathTest<Checker, Increment>` owns the parallel range walker, failure aggregation, and diagnostic range formatting.
- `test_full_range` executes one rounding mode; `test_full_range_all_roundings` repeats for nearest, upward, downward, and toward-zero rounding.

## Control Flow
A concrete exhaustive test supplies a checker type. The harness allocates work ranges protected by a mutex, starts `std::thread` workers, calls `Checker::check` for each range, atomically accumulates failures, prints progress and failing ranges, joins all workers, and asserts that the failure count is zero.

## Dependencies
- Includes observed directly: `src/__support/CPP/type_traits.h`, `src/__support/FPUtil/FPBits.h`, `src/__support/macros/properties/types.h`, `test/UnitTest/FPMatcher.h`, `test/UnitTest/Test.h`, `utils/MPFRWrapper/MPFRUtils.h`, `atomic`, `functional`, `iostream`, `mutex`, `sstream`, `thread`, `vector`.
- Uses MPFR wrappers, `FPBits`, libc type traits/properties, the unit-test framework, `<thread>`, `<atomic>`, `<mutex>`, streams, and vectors.

## Integration Points
All exhaustive math tests in this directory include this header and instantiate either the generic checkers or custom checker classes. The CMake file exposes it as the `.exhaustive_test` target.

## Risks
- The loop form includes both start and stop values inside checker implementations, so callers must pass ranges consistently with the intended half-open comments.
- Thread count comes from `std::thread::hardware_concurrency`; unusual platforms may return low or unexpected values.
- Exhaustive runs can be expensive and are intended for explicit execution rather than ordinary post-build runs.

## Test/Build Signals
- Compile signal: concrete checkers provide `FloatType`, `FPBits`, `StorageType`, and a compatible `check` method.
- Runtime signal: progress percentages appear, followed by `Test PASSED` and an assertion that the failure count is zero.
- Failure signal: failing subranges are printed to stderr with hexadecimal and floating-point bounds.
