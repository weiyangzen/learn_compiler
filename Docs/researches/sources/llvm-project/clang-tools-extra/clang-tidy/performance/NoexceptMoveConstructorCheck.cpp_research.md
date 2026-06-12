# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptMoveConstructorCheck.cpp

## Purpose
This implementation checks move constructors and move assignment operators for missing noexcept specifications. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 44 lines long in this checkout.

## Important APIs/data structures
- includes `"NoexceptMoveConstructorCheck.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- defines methods: `NoexceptMoveConstructorCheck::registerMatchers`, `NoexceptMoveConstructorCheck::reportMissingNoexcept`, `NoexceptMoveConstructorCheck::reportNoexceptEvaluatedToFalse`
- diagnostic: "move %select{assignment operator|constructor}0s should be marked noexcept"
- diagnostic: "noexcept specifier on the move %select{assignment operator|constructor}0 evaluates to 'false'"

## Control flow
- registers matcher: cxxMethodDecl(unless(isDeleted()), anyOf(cxxConstructorDecl(isMoveConstructor()), isMoveAssignmentOperator())) .bind(BindFuncDeclName), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.

## Dependencies
- source-level include dependency `"NoexceptMoveConstructorCheck.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `NoexceptMoveConstructorCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/NoexceptMoveConstructorCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
