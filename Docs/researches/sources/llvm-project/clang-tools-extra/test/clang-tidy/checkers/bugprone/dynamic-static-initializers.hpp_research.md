# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/dynamic-static-initializers.hpp

## Purpose
This header regression test verifies `bugprone-dynamic-static-initializers` warnings for static variables in header files that may require runtime initialization.

## Important APIs/Data Structures
It defines recursive `fact`, runtime `sample`, `bar`, `bar2`, functions with local statics, a minimal `std::numeric_limits`, template statics, constexpr variable templates, and a late `constexpr` definition.

## Control Flow
Runtime-initialized globals and local statics call functions in initializers. Constant expressions and constexpr templates act as no-warning controls.

## Dependencies
The file uses `%check_clang_tidy` with flags disabling threadsafe statics and delayed template parsing.

## Integration Points
It exercises global and function-local static initializer classification in a header context, conservative treatment of non-constexpr calls, and exemption of constexpr/template constant initialization.

## Risks
The checker intentionally errs conservatively for calls like `bar2()` even if optimizers could fold them. Template and late-constexpr handling can cause false positives if constant evaluation is misclassified.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s bugprone-dynamic-static-initializers %t -- -- -fno-threadsafe-statics -fno-delayed-template-parsing`. Warnings are expected for `static_thing`, `dynamic_thing`, local `k`, and local `x`.
