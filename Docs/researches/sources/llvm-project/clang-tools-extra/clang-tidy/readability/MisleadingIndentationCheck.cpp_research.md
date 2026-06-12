# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MisleadingIndentationCheck.cpp

## Purpose
Implements a readability check that detects dangling-`else` indentation mismatches and statements that appear indented as if controlled by an unbraced `if`, `for`, or `while`.

## Important APIs/Data Structures
`getPrecedingIf` walks parents to locate preceding `if` nodes in an `else if` chain. `danglingElseCheck` compares expansion columns of matching `if` and `else`. `missingBracesCheck` scans adjacent statements in a compound statement and compares indentation columns.

## Control Flow
Matchers bind `if` statements with `else` branches and compound statements containing `if`, `for`, or `while`. `check` runs the dangling-else check for matched `if` nodes and the missing-braces indentation check for matched compound statements.

## Dependencies
Depends on clang AST context parent lookup, AST matchers, source-manager line/column queries, and `utils::lexer::getPreviousTokenAndStart`.

## Integration Points
This check emits diagnostics and notes only; it does not insert braces. It uses source-spelled traversal so reported indentation corresponds to written code.

## Risks
The header notes that mixed tabs and spaces can make results unreliable. Macro locations, same-line bodies, and tokens not at line starts are skipped to reduce false positives.

## Test/Build Signals
Tests should cover dangling `else`, `else if` chains, unbraced `if`/`for`/`while`, same-line statements, macros, empty macros before statements, tabs/spaces assumptions, and note locations.
