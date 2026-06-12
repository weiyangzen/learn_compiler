# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ShrinkToFitCheck.cpp

## Purpose
Implements `modernize-shrink-to-fit`, replacing copy-and-swap capacity reduction idioms with `shrink_to_fit()`.

## Important APIs/Data Structures
Uses matchers for `CXXMemberCallExpr`, `CXXConstructExpr`, `MemberExpr`, `DeclRefExpr`, and bound `ValueDecl` identity to ensure the temporary and swap target reference the same container.

## Control Flow
The matcher finds calls like `T(x).swap(x)` or pointer variants for standard `basic_string`, `deque`, and `vector`. `check` builds a replacement from the original container source text, choosing `.shrink_to_fit()` or `->shrink_to_fit()` depending on unary pointer use, and replaces the whole member call when not in a macro.

## Dependencies
Depends on AST context/matchers, lexer source text extraction, and `StringRef`.

## Integration Points
Registered as `modernize-shrink-to-fit`. Traversal is source-spelled only and language-gated to C++11.

## Risks
The matcher only covers selected standard containers and a specific idiom shape. Replacement source text must preserve pointer/member access correctly.

## Test/Build Signals
Tests should include object and pointer forms, unsupported containers, unrelated swap calls, macro locations, and standard containers with aliases or qualifications.
