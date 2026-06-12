# Research: sources/llvm-project/lldb/source/API/SBFrame.cpp

## Purpose
`SBFrame.cpp` implements the public `lldb::SBFrame` wrapper over `lldb_private::StackFrame` and its execution context. It exposes stack-frame metadata, registers, variables, expression evaluation, language-specific data, and display helpers to LLDB's stable SB API.

## Important APIs/data structures
The central state is `m_opaque_sp`, an `ExecutionContextRef` that can recover a `StackFrameSP`. Most APIs first call `GetStoppedExecutionContext(m_opaque_sp)` and return empty SB wrappers or sentinel values on failure. Important public surfaces include symbol accessors (`GetModule`, `GetCompileUnit`, `GetFunction`, `GetSymbol`, `GetBlock`, `GetLineEntry`), frame-address/register APIs (`GetPC`, `SetPC`, `GetSP`, `GetFP`, `GetRegisters`, `FindRegister`), variable APIs (`FindVariable`, `FindValue`, `GetVariables`, `GetValueForVariablePath`), expression APIs (`EvaluateExpression` overloads), and state predicates (`IsInlined`, `IsArtificial`, `IsSynthetic`, `IsHidden`). Helper routines include `IsInRequestedScope`, `FetchVariablesUnlessInterrupted`, and `FetchRecognizedArguments`.

## Control flow
Most methods instrument with `LLDB_INSTRUMENT_VA`, validate stopped execution context, fetch `StackFrame *`, then delegate into `StackFrame`, `RegisterContext`, `Target`, or symbol objects. `FindValue` switches on `ValueType` to search variables, registers, register sets, or persistent expression results. `GetVariables` builds `SBVariablesOptions`, fetches and filters all variables, honors debugger interrupts, then appends recognized stack-frame arguments. Expression evaluation builds `SBExpressionOptions`, selects language from target or frame, optionally installs a pretty stack trace, and calls `Target::EvaluateExpression`.

## Dependencies
This file depends on LLDB target/process/thread/frame internals, symbol model classes, value-object classes, `SBValue`, `SBValueList`, `SBVariablesOptions`, `SBExpressionOptions`, `SBStructuredData`, instrumentation, logging, and LLVM `Expected`/pretty-stack-trace support.

## Integration points
`SBFrame` is returned by thread and frame-list APIs and feeds other SB wrappers such as `SBModule`, `SBFunction`, `SBLineEntry`, `SBThread`, `SBValue`, and `SBStructuredData`. It is a major bridge from stopped process state into debugger clients and expression evaluation.

## Risks
Many APIs only work when the process is stopped; running-process errors are logged and often converted into empty wrappers. Some methods return pooled `ConstString` C strings, so callers must not assume mutable ownership. Variable enumeration can be expensive and interruptible. Register and memory-related operations depend on a live `RegisterContext`. There is a subtle apparent bug in `FetchVariablesUnlessInterrupted`: `num_produced++` is outside the loop, so interrupt progress text may underreport produced variables.

## Test/build signals
Relevant coverage should include SB API frame inspection, variable lookup by scope, dynamic value behavior, register lookup, expression evaluation while stopped versus running, recognized-frame arguments, and display formatting. Build failures would likely surface through API signature drift in `StackFrame`, `Target`, `RegisterContext`, `SBVariablesOptions`, or value-object APIs.
