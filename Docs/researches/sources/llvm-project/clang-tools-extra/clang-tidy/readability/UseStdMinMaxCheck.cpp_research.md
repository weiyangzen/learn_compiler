# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UseStdMinMaxCheck.cpp

## Purpose
Implements the `readability-use-std-min-max` clang-tidy check. The check detects simple `if` statements that conditionally assign one compared value to another and rewrites them to `std::min` or `std::max`, including insertion of `<algorithm>`.

## Important APIs/Data Structures
The main public hooks implemented here are `UseStdMinMaxCheck::registerMatchers`, `registerPPCallbacks`, `storeOptions`, and `check`. Helper functions include `minCondition`, `maxCondition`, `getReplacementCastType`, `getNonTemplateAlias`, and `createReplacement`. The file uses AST matcher bindings named `if`, `CondLhs`, `CondRhs`, `AssignLhs`, `AssignRhs`, and `binaryOp`, plus `utils::IncludeInserter` for header fixes.

## Control Flow
Matcher registration selects `if` statements without `else`, outside macros, whose condition is a comparison and whose body is a direct assignment or one-statement compound assignment. `check()` extracts the bound nodes, decides whether the pattern is a min or max assignment using structural statement identity, and emits a diagnostic with a replacement for the whole `if` statement. Replacement construction preserves trailing/interior comments around the then statement and adds an explicit template argument when mixed comparison types would otherwise change overload behavior.

## Dependencies
Depends on `UseStdMinMaxCheck.h`, `../utils/ASTUtils.h`, Clang AST/ASTMatchers/Lexer/Preprocessor APIs, and the clang-tidy include insertion utility exposed by the header.

## Integration Points
Registered through the readability module outside this file. It integrates with preprocessing via `IncludeInserter.registerPreprocessor`, with fix-it generation via `diag`, and with AST identity through `tidy::utils::areStatementsIdentical`.

## Risks
Correctness depends on source text extraction ranges and comment normalization. Macro locations are deliberately excluded, but mixed-type comparisons, aliases, integer literals, and typedef/template aliases are fragile areas. Structural identity may reject equivalent source forms that differ syntactically, which is a conservative false negative.

## Test/Build Signals
Build coverage comes through the readability check library and the include of this `.cpp` in its module CMake list. Expected behavioral coverage is clang-tidy check tests for replacement text, include insertion, comments, macros, and mixed-type template argument handling.
