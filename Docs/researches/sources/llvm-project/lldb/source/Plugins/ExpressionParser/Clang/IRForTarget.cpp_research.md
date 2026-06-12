# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/IRForTarget.cpp

## Purpose

`IRForTarget.cpp` rewrites Clang-generated LLVM IR so an expression can be JIT-compiled and run inside the target process. It externalizes result storage, resolves debuggee variables/symbols/classes, rewrites Objective-C runtime artifacts, removes local static guards, and redirects variable references through LLDB's materializer struct.

## Important APIs and Data Structures

- `IRForTarget::runOnModule(...)` is the top-level rewrite pipeline.
- `CreateResultVariable(...)` converts `__$lldb_expr_result*` globals into persistent variables registered with `ClangExpressionDeclMap`.
- `RewriteObjCConstStrings(...)` and `RewriteObjCSelector(...)` replace static Objective-C constants/selectors with runtime calls.
- `RewritePersistentAllocs(...)` converts user persistent variable allocas into external globals.
- `MaybeHandleVariable(...)`, `HandleSymbol(...)`, `HandleObjCClass(...)`, `ResolveExternals(...)`, and `ReplaceVariables(...)` resolve external references and materializer offsets.
- `RemoveCXAAtExit(...)` and `RemoveGuards(...)` excise unwanted generated runtime calls/static guards.
- `UnfoldConstant(...)` recursively replaces constant users with instructions.
- `FunctionValueCache` memoizes synthesized per-function values.

## Control flow

The pass records module data layout and pointer-sized integer type, finds the wrapper function, makes it externally visible, creates the persistent result variable, scans all functions/basic blocks to remove guards, rewrite persistent allocas, and drop `__cxa_atexit`, rewrites Objective-C constant strings and selectors, resolves call arguments, resolves external globals/classes/symbols on the main function, replaces variable references with GEPs into `$__lldb_arg`, then runs pointer-signing fixup injection.

## Dependencies

This implementation depends on LLVM IR constants/instructions/modules/metadata, Clang `NamedDecl`/types, `ClangExpressionDeclMap`, `ClangUtil`, `TypeSystemClang`, `IRExecutionUnit`, `IRInterpreter`, pointer-signing fixups, LLDB target/type utilities, diagnostics streams, and expression logging.

## Integration points

`ClangExpressionParser::PrepareForExecution` uses this transformer before interpretation/JIT. It relies on `ASTResultSynthesizer` metadata, `ClangExpressionDeclMap` variable layout and symbol lookup, `IRExecutionUnit` target symbol lookup, and `Materializer` struct layout consumed when the expression runs.

## Risks

The code depends on Clang-emitted global names and metadata such as `clang.global.decl.ptrs` and `clang.decl.ptr`. Objective-C rewrites require `CFStringCreateWithBytes` and `sel_registerName` in the target. Constant unfolding supports only selected constant expression forms. Capturing non-local variables is rejected. Materializer argument order must match source wrapping (`this`, `self`, `_cmd`, `$__lldb_arg`).

## Test/Build Signals

Signals include successful expression JIT on local/global/persistent variables, result `$N` creation, Objective-C string/selector expressions working in injected code, class and ivar symbol resolution, no generated `__cxa_atexit`/guard side effects, pointer-auth targets passing expression tests, and verbose IR logs showing expected rewrite stages.
