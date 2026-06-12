# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MultipleNewInOneExpressionCheck.cpp

## Purpose
Implements detection of expressions that contain more than one potentially throwing `new`, where one allocation can leak if a later allocation in the same full expression throws before ownership is established.

## Important APIs/Data Structures
Defines `hasHandlerFor` for try handlers and `mayThrow` for `CXXNewExpr`. Matchers bind pairs such as `new1`, `new2`, `arg1`, `arg2`, and `new2_in_new1`.

## Control Flow
`registerMatchers` identifies multiple allocations in function-call arguments, constructor arguments, binary operators, and nested new expressions while accounting for exception handlers for `std::bad_alloc`/`std::exception`. `check` emits diagnostics that distinguish sequenced-after and nested allocation hazards.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, and `Lexer`. It uses `CXXNewExpr`, exception specifications, `CXXTryStmt`, handler matching, and source-order comparisons.

## Integration Points
Integrated as a C++11-or-later AST check for allocation expressions. It emits diagnostics but no automatic ownership rewrite.

## Risks
Sequencing and exception-safety reasoning is subtle; the check may miss allocations hidden behind factory calls or warn where custom non-throwing allocation semantics are used. It relies on static exception information and standard exception type names.

## Test/Build Signals
Tests should cover multiple call arguments, nested `new`, `nothrow` new, exception handlers, binary operators, smart-pointer construction patterns, and language gating. Build signals include CXX exception/matcher API compatibility.
