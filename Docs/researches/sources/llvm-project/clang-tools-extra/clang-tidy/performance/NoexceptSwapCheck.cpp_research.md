# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptSwapCheck.cpp

## Purpose
This implementation checks swap functions and related methods for missing noexcept specifications. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 60 lines long in this checkout.

## Important APIs/data structures
- includes `"NoexceptSwapCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- declares `class type`
- defines methods: `NoexceptSwapCheck::registerMatchers`, `NoexceptSwapCheck::reportMissingNoexcept`, `NoexceptSwapCheck::reportNoexceptEvaluatedToFalse`, `NoexceptSwapCheck::reportMissingNoexcept`
- diagnostic: "swap functions should be marked noexcept"
- diagnostic: "noexcept specifier on swap function evaluates to 'false'"

## Control flow
- registers matcher: functionDecl(unless(isDeleted()), hasAnyName("swap", "iter_swap"), anyOf(MethodMatcher, FunctionMatcher)) .bind(BindFuncDeclName), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.

## Dependencies
- source-level include dependency `"NoexceptSwapCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `NoexceptSwapCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptSwapCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
