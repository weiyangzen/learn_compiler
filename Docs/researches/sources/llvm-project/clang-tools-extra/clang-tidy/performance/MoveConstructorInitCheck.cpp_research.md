# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/MoveConstructorInitCheck.cpp

## Purpose
This implementation detects move constructors that copy base classes or members instead of moving them in the initializer list. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 84 lines long in this checkout.

## Important APIs/data structures
- includes `"MoveConstructorInitCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- declares `class type`
- declares `class member`
- defines methods: `MoveConstructorInitCheck::registerMatchers`, `MoveConstructorInitCheck::check`, `MoveConstructorInitCheck::MoveConstructorInitCheck`
- diagnostic: "move constructor initializes %select{class member|base class}0 by calling a copy constructor"
- diagnostic: "copy constructor being called"
- diagnostic: "candidate move constructor here"

## Control flow
- registers matcher: traverse(TK_AsIs, cxxConstructorDecl( unless(isImplicit()), isMoveConstructor(), hasAnyConstructorInitializer( cxxCtorInitializer( withInitializer(cxxConstructExpr(hasDeclaration( cxxConstructorDecl(isCopyConstructor()) .bind("ctor"))))) .bind("move-init")))),...
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"MoveConstructorInitCheck.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `MoveConstructorInitCheck` for module registration and external construction by clang-tidy factories.

## Risks
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/MoveConstructorInitCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
