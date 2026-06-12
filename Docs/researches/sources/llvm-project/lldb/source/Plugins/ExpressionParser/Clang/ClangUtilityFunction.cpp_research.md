# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangUtilityFunction.cpp

## Purpose

`ClangUtilityFunction.cpp` implements self-contained Clang-compiled helper functions that LLDB can inject into the target process. These helpers support expression runtime services such as dynamic checks.

## Important APIs and Data Structures

- `ClangUtilityFunction` wraps function text with expression prefix/suffix and optionally emits a temporary source file for debugging.
- `Install(...)` parses, JITs, and registers the utility function in the target process.
- `ClangUtilityFunctionHelper::ResetDeclMap(...)` creates a `ClangExpressionDeclMap` without a result delegate.
- `m_jit_start_addr`, `m_execution_unit_sp`, and `m_jit_process_wp` come from `UtilityFunction`.

## Control flow

Construction prepares full translation-unit text and, when debugging is enabled, writes a temporary source file and injects a `#line` directive. Installation rejects duplicate installs, validates target/process/stopped state, creates a decl map, parses with `ClangExpressionParser`, prepares JIT execution with `eExecutionPolicyAlways`, records the target process and optional JIT debug module, calls `DidParse`, and resets the decl map.

## Dependencies

The implementation depends on Clang expression parser/source/declaration map components, persistent Clang variables for AST importing, LLDB target/process/module APIs, host file utilities, diagnostics, and streams.

## Integration points

`IRDynamicChecks` and language runtimes can create utility functions and then call `Install` to make helper addresses available for IR instrumentation or debugger calls.

## Risks

Installation requires a stopped process because parsing/JIT setup may allocate memory or call target code. Temporary file creation failures silently fall back to non-file-backed text. The decl map must be reset on all parse paths to avoid stale context.

## Test/Build Signals

Signals include utility functions installing only once, clear diagnostics for invalid target/process/running process, callable JIT start/end addresses, debug info modules appended to target images, and dynamic checker helpers resolving their start addresses.
