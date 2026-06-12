# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-control-flow.cpp

## Purpose
Tests `readability-redundant-control-flow`, removing unnecessary `return;` at the end of void functions and `continue;` at the end of loops.

## Important APIs/Data Structures
Uses void functions, loops, nested control flow, templates, explicit specializations, macros, preprocessor blocks, and semicolon-distance edge cases.

## Control Flow
Positive cases end a function or loop body with redundant control flow and expect diagnostics/fixes. Negative cases place returns/continues where they still affect flow or occur inside nested constructs/macros.

## Dependencies
Depends on clang statement traversal, compound statement boundaries, source range deletion, and FileCheck fix verification.

## Integration Points
Exercises a control-flow readability check at both AST and raw-source levels, including preservation of preprocessor lines around deleted statements.

## Risks
Deleting a `return` or `continue` from the wrong scope changes behavior. The test particularly guards nested statements, templates, macros, and nearby preprocessor directives.

## Test/Build Signals
Passing requires warnings and fixes for redundant final statements while preserving all negative cases.
