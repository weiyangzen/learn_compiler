# Research: sources/llvm-project/lldb/include/lldb/Expression/UserExpression.h

## Purpose
Defines the core abstract base for expressions typed by users, including parse, completion, execution, context matching, and result finalization contracts.

## Important APIs/Data Structures
`UserExpression`, `Parse`, `Complete`, `CanInterpret`, `MatchesContext`, `Execute`, `FinalizeJITExecution`, `Evaluate`, `GetObjectPointer`, `GetObjectPointerValueObject`, `InstallContext`, `LockAndCheckContext`, and expression text/prefix/options fields.

## Control Flow
A caller constructs a user expression with source text, prefix, language, desired result type, and options. Derived classes parse in an `ExecutionContext`; `Execute` validates/locks the context, delegates to `DoExecute`, and finalization dematerializes side effects and produces persistent results. The static `Evaluate` helper wraps the whole process for one-off evaluation.

## Dependencies
Uses `Address`, base `Expression`, `Materializer`, `ExecutionContext`, `Target`, LLDB forward/private declarations, and expression evaluation options.

## Integration Points
This is the shared contract implemented by language/type-system expression evaluators and consumed by command handlers, REPL, breakpoints, watchpoints, and expression APIs.

## Risks
Context matching and locking are essential because expressions may outlive the immediate call through thread plans. Parse caching can be unsafe for some languages. Result memory can become invalid if it points into an expression stack frame.

## Test/Build Signals
Tests should cover parse/execute/finalize paths, completion, object-pointer context evaluation, expression errors with `kNoResult`, parse-cache opt-out, and stopped/running process context checks.
