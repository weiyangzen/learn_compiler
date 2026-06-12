# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/sizeof-expression.cpp

## Purpose
This file is a clang-tidy regression fixture for `bugprone-sizeof-expression`. It exercises suspicious `sizeof` forms: `sizeof(this)`, integer expressions, macro constants, comma expressions, nested `sizeof`, array and pointer size divisions, pointer arguments to generic functions, and comparisons of `sizeof(expr)` to constants.

## Important APIs/Data Structures
The fixture defines small stand-ins such as `S`, `M`, enums `E` and `EC`, arrays `A` and `B`, overloads `ReturnOverload`, and templates `ReturnTemplate`, `TestTrait*`, `Foo`, `Bar`, and `Baz`. It also declares `some_generic_function`, `IntP`, and `IntPP` to test call-argument patterns.

## Control Flow
The control flow is a sequence of independent test functions. Each suspicious expression is followed by `CHECK-MESSAGES`; accepted forms appear without expectations. Template functions are instantiated through wrapper calls so diagnostics are checked both in templates and after substitution.

## Dependencies
The only harness dependency is `%check_clang_tidy`. The RUN line enables `WarnOnSizeOfIntegerExpression` and disables delayed template parsing to make template diagnostics stable.

## Integration Points
The file integrates with clang-tidy's lit/FileCheck test suite and validates matcher behavior for C++ expressions, type traits, overload resolution, macro constants, template non-type parameters, arrays, pointers, and function-call arguments.

## Risks
The broad fixture is sensitive to AST changes around value dependence, array-to-pointer adjustment, macro source locations, and target integer sizes. False positives in template type expressions or valid array-size idioms would break compatibility for common metaprogramming patterns.

## Test/Build Signals
Passing means every expected warning text and line relation matches under `%check_clang_tidy`, including fix-independent diagnostic coverage for `sizeof(...)/sizeof(...)`, `sizeof(K)`, `sizeof(this)`, and constant comparisons.
