# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/CalleeNamespaceCheck.cpp

## Purpose
Implements a check ensuring function references in LLVM libc resolve to declarations inside the required `__llvm_libc` namespace macro, except for approved external functions and compiler builtins.

## Important APIs/Data Structures
Important APIs are `getOutermostNamespace`, the `IgnoredFunctions` string set, matcher registration for `declRefExpr(to(functionDecl()))`, and the diagnostic logic in `check()`.

## Control Flow
The matcher binds every function declaration reference. `check()` ignores compiler builtins, accepts functions whose outermost namespace is a macro-body expansion with the required prefix, skips known allowed external functions such as allocation functions and `__errno_location`, then reports the use site and notes the resolved declaration.

## Dependencies
Depends on AST matchers, declaration context traversal, `NamespaceConstants.h`, `llvm::StringSet`, and clang-tidy diagnostics.

## Integration Points
Registered as `llvmlibc-callee-namespace`. It enforces LLVM libc's internal namespace boundary at call/reference sites.

## Risks
The namespace check depends on macro expansion location and namespace-name prefix, so unusual namespace definitions can confuse it. The ignored-function allowlist must be maintained as policy evolves.

## Test/Build Signals
Build signal is llvmlibc module compilation. Tests should cover in-namespace functions, external functions, builtins, ignored allocation functions, bad callees, and diagnostic notes.
