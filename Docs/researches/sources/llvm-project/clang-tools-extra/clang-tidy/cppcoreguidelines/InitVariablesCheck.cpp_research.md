# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/InitVariablesCheck.cpp

## Purpose
Implements diagnostics and fix-its for uninitialized local variables of scalar/pointer/enum categories.

## Important APIs/data structures
Uses `IncludeInserter`, option `MathHeader`, matchers `isLocalVarDecl` and `isObjCForCollectionStmt`, and `utils::lexer::findNextTerminator`.

## Control flow
`registerMatchers()` selects local non-static definitions without initializers, excluding catches, ObjC collection loop variables, template instantiations, and range-for loop variables. `check()` skips invalid declarations and macro-origin names, picks an initializer (`false`, `0`, `NAN`, `nullptr`/`NULL`, or enum handling), emits a diagnostic, inserts the initializer, and adds the math include for floating types.

## Dependencies
Uses AST matchers, Objective-C statement AST, type classification, preprocessor callbacks, include insertion utilities, lexer utilities, and source managers.

## Integration points
Registered as `cppcoreguidelines-init-variables` in the listed module.

## Risks
Fix-it placement depends on terminator lookup; floating initialization adds a configured header; enum variables warn without a textual initializer.

## Test/build signals
Tests should cover each type category, C++03 vs C++11 pointer initialization, math include style/header option, macros, invalid declarations, catches, ObjC loops, and range-for variables.
