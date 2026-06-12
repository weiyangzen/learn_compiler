# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/assert-side-effect.cpp

## Purpose
Tests `bugprone-assert-side-effect`, warning when an `assert` condition performs work that disappears in release builds.

## Important APIs/Data Structures
Includes a local `assert.h` input and uses assignments, increments, function calls, overloaded operators, casts, lambdas or templates, and no-warning expressions. Includes: `#include <assert.h>`. Representative declarations: `bool badButIgnoredFunc(int a, int b) { return a * b > 0; }`; `class MyClass {`; `bool badFunc(int a, int b) { return a * b > 0; }`; `bool goodFunc(int a, int b) const { return a * b > 0; }`; `int operator-() { return 1; }`.

## Control Flow
The source exercises simple side effects, configured function-call assumptions, macro-expanded assert conditions, member and overloaded operations, and explicit safe cases where no diagnostic is expected. The source has 134 lines, 16 CHECK directives, and 16 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Depends on the local assert input header and `%check_clang_tidy` options for assert macro recognition. RUN lines: `RUN: %check_clang_tidy %s bugprone-assert-side-effect %t -- -config="{CheckOptions: {bugprone-assert-side-effect.CheckFunctionCalls: true, bugprone-assert-side-effect.AssertMacros: 'assert,assert2,my_assert,convoluted_assert,msvc_assert', bugprone-assert-side-effect.IgnoredFunctions: 'MyClass::badButIgnoredFunc'}}" -- -fexceptions -I %S/Inputs/assert-side-effect`

## Integration Points
Validates how the bugprone checker inspects expressions inside assert-like macros rather than ordinary runtime conditions. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
The check balances warning on side effects with avoiding false positives for pure calls. Macro source ranges and overloaded operators are the main fragility points.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 16 total CHECK lines.
