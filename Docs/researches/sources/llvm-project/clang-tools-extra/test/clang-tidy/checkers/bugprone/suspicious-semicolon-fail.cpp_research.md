# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-semicolon-fail.cpp

## Purpose
This negative fixture checks `bugprone-suspicious-semicolon` behavior when clang itself fails due to errors or warnings promoted to errors.

## Important APIs/Data Structures
It declares `bool g()` and a function `f` containing conditional code gated by preprocessor macros such as `ERROR` and `WERROR`.

## Control Flow
The file intentionally creates compile-failure paths. RUN commands invoke `not clang-tidy` and pipe output through FileCheck to assert the expected clang diagnostic behavior without extra tidy warnings.

## Dependencies
The test depends on `clang-tidy`, FileCheck, macro definitions `-DERROR` and `-DWERROR`, and clang diagnostic flags including `-Werror=unused-variable`.

## Integration Points
It validates that the checker cooperates with front-end failure handling and does not emit misleading warnings when the translation unit is already invalid.

## Risks
If clang diagnostic categories or unused-variable behavior changes, the negative harness may need updates. The checker must not mask or duplicate compiler errors.

## Test/Build Signals
Passing means the `not clang-tidy` invocations fail for the intended compiler reasons and FileCheck sees no unexpected warning or error text.
