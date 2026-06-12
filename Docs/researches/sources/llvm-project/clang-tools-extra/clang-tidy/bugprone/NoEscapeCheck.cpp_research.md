# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NoEscapeCheck.cpp

## Purpose
Implements detection of Objective-C block pointers marked `noescape` that are captured by escaping Grand Central Dispatch calls such as `dispatch_async` and `dispatch_after`.

## Important APIs/Data Structures
The matcher binds the escaping block argument as `arg-block`. `check` inspects captured variables and emits notes for the `noescape` attribute declaration.

## Control Flow
`registerMatchers` adds matchers for `dispatch_async` and `dispatch_after` calls with block arguments. `check` looks through the matched block capture list for variables carrying `NoEscapeAttr`, emits a primary diagnostic at the block, and notes the variable declaration.

## Dependencies
Depends on `ASTContext` and `ASTMatchFinder`. It uses block expressions, captured variables, attributes, and function call matching for dispatch APIs.

## Integration Points
Integrated as an Objective-C-aware clang-tidy AST check. Header language gating enables it when blocks are available.

## Risks
It is targeted to specific dispatch functions, so other escaping APIs are not covered. Capture analysis depends on Clang block semantics and may not infer escaping through wrappers.

## Test/Build Signals
Tests should cover `dispatch_async`, `dispatch_after`, noescape and ordinary variables, non-capturing blocks, nested blocks, wrappers, and language modes with blocks disabled. Build signals include BlockExpr and attribute API compatibility.
