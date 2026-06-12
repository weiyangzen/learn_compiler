# Research: sources/llvm-project/libc/test/src/stdio/printf_core/parser_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdio/printf_core/parser_test.cpp` contains LLVM libc stdio API tests for `parser`. It exercises the libc implementation through `LIBC_NAMESPACE` APIs and records expected POSIX/C behavior in focused unit-test cases.

## Important APIs/Data Structures
Important APIs and helpers include `parser` and helpers in the included headers. Local test cases are `Constructor`, `EvalRaw`, `EvalSimple`, `EvalOneArg`, `EvalBadArg`, `EvalOneArgWithFlags`, `EvalOneArgWithWidth`, `EvalOneArgWithPrecision`, `EvalOneArgWithTrivialPrecision`, `EvalOneArgWithShortLengthModifier`, `EvalOneArgWithLongLengthModifier`, `EvalOneArgWithBitWidthLengthModifier`, `EvalOneArgWithFastBitWidthLengthModifier`, `EvalOneArgWithAllOptions`, `EvalThreeArgs`, `EvalOneArgWithOverflowingWidthAndPrecision`, `EvalOneArgWithOverflowingWidthAndPrecisionAsArgs`, `IndexModeOneArg`, `IndexModeThreeArgsSequential`, `IndexModeThreeArgsReverse`, `IndexModeTenArgsRandom`, `IndexModeComplexParsing`, `IndexModeGapCheck`, `IndexModeTrailingPercentCrash`, `DoublePercentIsAllowedInvalidIndex`.

## Control Flow
The tests set up the minimum process, signal, file, stream, or buffer state needed for the target API, invoke the libc wrapper, and assert return values plus observable side effects. Cleanup is handled inside each test through close/free/reset operations where the source allocates resources.

## Dependencies
Direct includes are `src/__support/CPP/bit.h`, `src/__support/CPP/string_view.h`, `src/__support/arg_list.h`, `src/stdio/printf_core/parser.h`, `test/UnitTest/PrintfMatcher.h`, `test/UnitTest/Test.h`. These headers connect the test to libc implementation entry points, public macro/type shims, and LLVM libc unit-test matchers.

## Integration Points
The file is consumed by the nearest `CMakeLists.txt` in its test directory and contributes to that directory's libc test suite. It validates that the implementation header, public macro/type header, and test framework dependencies are wired together correctly.

## Risks
Risks are primarily environment-sensitive behavior: process signals, errno propagation, file descriptor/stream state, buffering, and platform feature availability. Tests that depend on death, signal delivery, temporary files, or descriptor state can be brittle if cleanup or blocking masks are wrong.

## Test/Build Signals
A good signal is successful compilation of the target and passing unit tests under the libc test runner. Failures usually identify an implementation contract mismatch, missing CMake dependency, unsupported platform behavior, or incorrect errno/signal side effect.
