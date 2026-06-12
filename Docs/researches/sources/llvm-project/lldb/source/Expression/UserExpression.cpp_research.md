# Research: sources/llvm-project/lldb/source/Expression/UserExpression.cpp

## Purpose

`UserExpression.cpp` implements the language-independent orchestration for parsing and evaluating LLDB user expressions. It validates execution context, selects language and execution policy, creates a language-specific expression object, handles fix-its and cancellation, executes the expression, and packages the result as a value object.

## Important APIs and Data Structures

- `UserExpression::Evaluate()` is the static high-level entry point used by commands and the REPL.
- `InstallContext()`, `LockAndCheckContext()`, and `MatchesContext()` capture and validate the process/frame context used for JIT execution.
- `GetObjectPointerValueObject()` and `GetObjectPointer()` resolve object pointer variables from a frame.
- `UserExpression::Execute()` wraps `DoExecute()` with progress reporting and optional persistent-result suppression.
- Important inputs include `ExecutionContext`, `EvaluateExpressionOptions`, expression text, prefix text, optional fixed-expression output, and optional context object.

## Control Flow

`Evaluate()` first validates any context object, dereferencing reference context objects when needed. It requires a target, requires a stopped process when a process exists, and changes the execution policy to interpretation-only when no process or no JIT support is available. It pushes the expression execution thread, merges explicit and option prefixes, infers language from target or frame if unspecified, and asks the target for a language-specific `UserExpression`.

Parsing runs through `Parse()` with diagnostics. On parse failure, optional fix-its are retried up to the configured count and diagnostics may include a suggested fixed expression. On parse success, top-level expressions can complete without execution, non-interpretable expressions are rejected under `eExecutionPolicyNever`, and normal expressions call `Execute()`. Results are pulled from the dematerialized expression variable and assigned the expression language; no-result expressions are represented by a generic status code.

## Dependencies

The implementation depends on `Target`, `Process`, `StackFrame`, `ThreadList::ExpressionExecutionThreadPusher`, `EvaluateExpressionOptions`, `DiagnosticManager`, `ExpressionVariable`, `ValueObjectConstResult`, language-specific user expression factories, `Progress`, `StateAsCString`, `TypeSystem`, and DWARF/source-language enums.

## Integration Points

Commands, watch/evaluate features, and `REPL` call `UserExpression::Evaluate()`. Language plugins provide the concrete expression parser/executor through `Target::GetUserExpressionForLanguage()`. The execution path delegates to subclasses such as `LLVMUserExpression`, which use `Materializer`, `IRExecutionUnit`, JIT thread plans, or the IR interpreter. Persistent expression state is updated or pruned after execution.

## Risks

Evaluation is sensitive to process state and context identity: expressions may allocate memory, call functions, or depend on a specific frame address. Fix-it retry logic must avoid showing stale or misleading diagnostics. Switching to `eExecutionPolicyNever` for non-JIT processes only works if parsing marks the expression interpretable. Cancellation callbacks occur before parse, before execution, and after completion, so callers must handle interrupted results at each stage.

## Test/Build Signals

Build signals include successful linkage with expression subclasses, target language factories, diagnostics, and progress APIs. Runtime signals include expression evaluation in stopped and running processes, no-process constant evaluation, context-object expressions, fix-it retries, cancellation at all phases, top-level code execution, persistent-result suppression, no-result reporting, and execution-policy fallback when JIT is unavailable.
