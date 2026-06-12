# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptDestructorCheck.cpp

## Purpose
This implementation ensures user-provided destructors are explicitly marked noexcept where appropriate. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 37 lines long in this checkout.

## Important APIs/data structures
- includes `"NoexceptDestructorCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `NoexceptDestructorCheck::registerMatchers`, `NoexceptDestructorCheck::reportMissingNoexcept`, `NoexceptDestructorCheck::reportNoexceptEvaluatedToFalse`, `NoexceptDestructorCheck::reportMissingNoexcept`
- diagnostic: "destructors should be marked noexcept"
- diagnostic: "noexcept specifier on the destructor evaluates to 'false'"

## Control flow
- registers matcher: functionDecl(unless(isDeleted()), cxxDestructorDecl()) .bind(BindFuncDeclName), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.

## Dependencies
- source-level include dependency `"NoexceptDestructorCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `NoexceptDestructorCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptDestructorCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
