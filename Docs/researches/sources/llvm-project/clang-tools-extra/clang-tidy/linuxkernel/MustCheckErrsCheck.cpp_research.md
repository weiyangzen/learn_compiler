# Research: sources/llvm-project/clang-tools-extra/clang-tidy/linuxkernel/MustCheckErrsCheck.cpp

## Purpose
Implements a Linux kernel check that warns when return values from `linux/err.h` helpers, or functions directly forwarding such values, are ignored.

## Important APIs/Data Structures
Important APIs are `registerMatchers` and `check`. The matcher data structures include `ErrFn`, `NonCheckingStmts`, `ReturnToCheck`, and `ReturnsErrFn`, all built from AST matcher expressions.

## Control Flow
Matcher registration first finds direct calls to `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, `ERR_CAST`, or `PTR_ERR_OR_ZERO` whose parent is a compound statement or label statement, which indicates an unused expression. It also finds calls to functions containing a return statement that returns one of those helpers. `check()` emits either a direct unused-result diagnostic or a transitive error-value diagnostic.

## Dependencies
Depends on Clang AST matchers, `CallExpr`, `FunctionDecl`, `ReturnStmt`, and clang-tidy diagnostics.

## Integration Points
Registered by `LinuxKernelTidyModule.cpp` as `linuxkernel-must-check-errs`. It relies on AST traversal in Linux kernel translation units rather than preprocessor callbacks.

## Risks
The transitive heuristic only recognizes direct descendants returning error helpers and can miss deeper or indirect wrappers. Parent checks limited to compound and label statements intentionally focus on ignored-expression contexts and may not catch all dead uses.

## Test/Build Signals
Build signal is inclusion in `clangTidyLinuxKernelModule`. Tests should include direct ignored helpers, used helper return values, wrapper functions, labels, and nested wrappers that should or should not warn.
