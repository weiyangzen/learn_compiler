# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/TriviallyDestructibleCheck.cpp

## Purpose
This implementation flags types or members whose non-trivial destruction prevents trivial destructibility. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 76 lines long in this checkout.

## Important APIs/data structures
- includes `"TriviallyDestructibleCheck.h"`, `"../utils/LexerUtils.h"`, `"../utils/Matchers.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`
- declares `class is`
- defines methods: `llvm::any_of`, `TriviallyDestructibleCheck::registerMatchers`, `TriviallyDestructibleCheck::check`, `FixItHint::CreateInsertion`, `FixItHint::CreateRemoval`
- diagnostic: "class %0 can be made trivially destructible by defaulting the destructor on its first declaration = default"
- diagnostic: "destructor definition is here"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: cxxDestructorDecl( isDefaulted(), isOutOfLine(), unless(anyOf(isVirtual(), ofClass(cxxRecordDecl( anyOf(hasBase(unless(isTriviallyDestructible())), has(fieldDecl(unless( hasType(isTriviallyDestructible())))))))))) .bind("decl"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.

## Dependencies
- source-level include dependency `"TriviallyDestructibleCheck.h"`
- source-level include dependency `"../utils/LexerUtils.h"`
- source-level include dependency `"../utils/Matchers.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.

## Integration points
- paired header declares `TriviallyDestructibleCheck` for module registration and external construction by clang-tidy factories.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/TriviallyDestructibleCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
