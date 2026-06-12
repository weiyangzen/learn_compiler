# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionParser.cpp

## Purpose

`ClangExpressionParser.cpp` implements LLDB's Clang-backed expression parser. It configures a Clang compiler instance for the target, parses or completes expression source, translates Clang diagnostics into LLDB diagnostics, rewrites expressions using fix-its, emits LLVM IR, runs LLDB IR passes, and prepares expressions for interpretation or JIT execution.

## Important APIs and Data Structures

- `ClangExpressionParser::ClangExpressionParser` configures target, language, diagnostics, source manager, preprocessor, AST context, modules, code generation, and pointer-auth options.
- `Parse`, `ParseInternal`, `Complete`, `RewriteExpression`, and `DoPrepareForExecution` implement the `ExpressionParser` interface.
- `LLDBPreprocessorCallbacks` tracks user module imports and registers exported modules in persistent state.
- `ClangDiagnosticManagerAdapter` converts Clang diagnostics into `DiagnosticManager` entries and preserves error fix-its in `ClangDiagnostic`.
- `CodeComplete` collects deterministic LLDB completion suggestions from Clang completion results.
- Helpers configure include/module paths, target ABI, target options, language options, default diagnostics, C++ keyword removal for C/ObjC modes, pointer authentication, and fix-it application.

## Control flow

Construction requires an execution scope with a target. It creates a `CompilerInstance`, installs LLDB's VFS, configures target triple/CPU/ABI/features, creates diagnostics with the target error limit, creates `TargetInfo`, configures language options from the expression language and runtime, sets codegen/debug-info options, creates file/source/preprocessor infrastructure, removes C++ keywords for C-family expressions that are internally parsed as C++, installs module preprocessor callbacks, creates the AST context wrapped by `TypeSystemClang`, and creates an LLVM code generator.

`ParseInternal` installs the diagnostic manager, creates either a temporary real main file or memory-buffer main file, begins the diagnostic source file, obtains `ClangExpressionHelper`, sets an optional code-completion point, builds an AST consumer chain, creates Sema, attaches module AST reader state if needed, installs `ClangExpressionDeclMap` as an external source, parses the AST, tears down Sema, reports module import errors, and commits persistent declarations only on zero errors.

`Complete` attaches a `CodeComplete` consumer and parses without codegen. `RewriteExpression` applies collected Clang fix-its through Clang edit/rewrite APIs and stores the fixed source in `DiagnosticManager`. `DoPrepareForExecution` releases the generated LLVM module, finds the expression function, creates an `IRExecutionUnit`, runs language-runtime early passes, invokes `IRForTarget`, checks whether interpretation is possible, installs dynamic checkers when required, runs late passes, and obtains runnable target addresses when JIT/top-level execution is needed.

## Dependencies

The implementation depends on Clang frontend, diagnostics, codegen, source, preprocessor, Sema, rewrite, module, and code-completion APIs; LLVM IR, target, crash recovery, and filesystem utilities; LLDB `Expression`, `ClangUserExpression`, `DiagnosticManager`, `IRExecutionUnit`, `IRForTarget`, `IRInterpreter`, `IRDynamicChecks`, `ClangExpressionDeclMap`, `ClangExpressionHelper`, `ClangPersistentVariables`, `ClangModulesDeclVendor`, `ExecutionContext`, target/process/runtime APIs, and platform/resource helpers.

## Integration points

`ClangUserExpression` supplies expression text, language, function name, type-system helper, module-import state, and options. `ClangExpressionDeclMap` is installed as the Clang external source and later used by `IRForTarget`. Persistent variables record module imports and persistent declarations. Language runtimes can provide custom IR passes and Objective-C runtime settings. `IRExecutionUnit` owns the module and provides runnable addresses for the target.

## Risks

Constructor failures cannot return rich errors, so later methods must tolerate missing compiler state. Language fallback intentionally parses C/Objective-C as C++/ObjC++, which affects keyword handling and diagnostics. Temporary real files are needed for debug info and completion, so source-location behavior depends on file creation success. Diagnostic source-range handling is delicate and can hide wrapper locations. External source multiplexing with modules must keep ASTReader and decl-map ordering correct. Execution preparation must respect policy: static interpretation, JIT-only, top-level insertion, no-process errors, and dynamic checker installation all have distinct failure modes.

## Test/Build Signals

Build signals include compatibility with current Clang/LLVM frontend, codegen, diagnostics, and module APIs. Runtime signals include parsing expressions in C, C++, Objective-C, and unknown-language frames; code completion; fix-it rewriting; importing modules; generating debug info; pointer-auth arm64e behavior; static interpretation without a process; JIT execution with materialized variables; top-level code insertion; and dynamic-checker validation.
