# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangFunctionCaller.cpp

## Purpose

`ClangFunctionCaller.cpp` builds and parses a Clang-generated wrapper function that calls a target function using a struct of arguments. This lets LLDB delegate ABI-specific call lowering to Clang while still passing a uniform `void *` payload to injected code.

## Important APIs and Data Structures

- `ClangFunctionCaller::CompileFunction(...)` synthesizes wrapper source, parses it, and marks the caller compiled.
- `ClangFunctionCallerHelper::ASTTransformer(...)` installs `ASTStructExtractor` to discover wrapper struct layout.
- `m_wrapper_function_text`, `m_wrapper_function_name`, `m_wrapper_struct_name`, and inherited argument/return state drive generated source.
- `ClangExpressionParser` performs parsing and IR generation.

## Control flow

Compilation first avoids duplicate work if already compiled, then pins expression compilation to the requested thread. It emits an `extern "C"` wrapper taking `void *input`, defines a struct with `fn_ptr`, argument fields, and `return_value`, and fills the call expression from either the function prototype or provided argument values. It then creates a `ClangExpressionParser` with pointer-auth codegen disabled and parses the generated source.

## Dependencies

This file depends on `FunctionCaller`, `ASTStructExtractor`, `ClangExpressionParser`, Clang AST/codegen headers, LLVM IR support, target/process/thread execution classes, and LLDB diagnostics/logging.

## Integration points

The generated wrapper is later inserted into the target process by inherited `FunctionCaller` machinery. The AST transformer connects parsed struct layout back to LLDB so `WriteFunctionArguments` and thread plans can materialize the call payload correctly.

## Risks

Type-name stringification must produce source text Clang can reparse. Unprototyped or variadic functions are only partially handled. The implementation asserts a process exists and returns parser diagnostics if the process has disappeared. Pointer authentication is explicitly disabled for this snippet because raw function addresses are passed in.

## Test/Build Signals

Signals include successful `expr`/API function calls with multiple argument types, correct return-value storage in the wrapper struct, robust diagnostics for missing argument types, and no ABI regressions in thread-plan function calls.
