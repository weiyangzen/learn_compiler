# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MisplacedArrayIndexCheck.cpp

## Purpose
Implements `readability-misplaced-array-index`, which warns on unusual array-subscript syntax where the integer appears on the left and the pointer/array expression appears inside brackets.

## Important APIs/Data Structures
The implementation uses a single AST matcher for `arraySubscriptExpr` with integer-typed LHS and pointer-typed RHS. It uses `tooling::fixit::getText` to recover source text for the two sides when a direct swap is safe.

## Control Flow
`registerMatchers` binds source-as-is array subscript expressions with the reversed operand types. `check` emits a diagnostic at the expression start. It only attaches fix-its when the RHS, after ignoring parens and implicit casts, is a `StringLiteral`, `DeclRefExpr`, or `MemberExpr`, then swaps the LHS and RHS source ranges.

## Dependencies
Uses AST matchers, `ASTContext`, `Lexer`, `clang/Tooling/FixIt.h`, and Clang expression type APIs.

## Integration Points
Backs `MisplacedArrayIndexCheck.h` and is registered by the readability module. The check is independent and has no options.

## Risks
The diagnostic applies broadly, but fix-its are intentionally narrow to avoid changing evaluation or formatting for complex RHS expressions. Source text recovery must preserve original tokens and can be risky around macros or side effects.

## Test/Build Signals
Tests should cover simple arrays, string literals, member expressions, complex RHS expressions with warning-only behavior, macro cases, and exact source-swap fix-its.
