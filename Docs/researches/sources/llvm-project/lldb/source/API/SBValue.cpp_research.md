# Research: sources/llvm-project/lldb/source/API/SBValue.cpp

## Purpose

`SBValue.cpp` implements LLDB's public `SBValue` API as a stable wrapper around `ValueObject` and `ValueImpl`. It exposes value inspection, child traversal, dynamic/synthetic value policy, expression evaluation, data mutation, address queries, persistence, and watchpoint creation to external API clients.

## Important APIs and Data Structures

- `SBValue` stores `ValueImplSP m_opaque_sp`, which tracks the root `ValueObject`, preferred dynamic value mode, synthetic-value policy, and optional API name override.
- `ValueLocker` is used by `GetSP(ValueLocker&)` to safely acquire the current `ValueObjectSP` and report locker errors through `SBError`.
- Inspection APIs include `GetName()`, `GetTypeName()`, `GetValue()`, `GetSummary()`, `GetLocation()`, `GetByteSize()`, `GetType()`, `GetDeclaration()`, and numeric conversion helpers.
- Child/value construction APIs include `GetChildAtIndex()`, `GetChildMemberWithName()`, `CreateChildAtOffset()`, `CreateValueFromExpression()`, `CreateValueFromAddress()`, `CreateValueFromData()`, `CreateBoolValue()`, `Cast()`, `Dereference()`, `AddressOf()`, and `Clone()`.
- Formatting and formatter APIs include `GetTypeFormat()`, `GetTypeSummary()`, `GetTypeFilter()`, `GetTypeSynthetic()`, `GetDescription()`, `GetFormat()`, and `SetFormat()`.
- Execution-context APIs return `SBTarget`, `SBProcess`, `SBThread`, and `SBFrame`; `Watch()` and `WatchPointee()` create `SBWatchpoint` objects.

## Control Flow

Most methods instrument the call, lock or retrieve the underlying `ValueObject`, return an empty/default SB object when invalid, then delegate to `ValueObject`. `SetSP` overloads build a new `ValueImpl` with target defaults for dynamic and synthetic values when a target exists. Dynamic/static/synthetic selectors build proxy `ValueImpl` instances rooted at the same original value.

Expression APIs derive an execution context from the value or target, set conservative default expression options, then call into `ValueObject` or `Target::EvaluateExpression`. Description flow maps LLDB description levels to `DumpValueObjectOptions` before dumping. Watchpoint flow validates read/write selection, scope, load address, byte size, and target, then calls `Target::CreateWatchpoint` and copies declaration metadata when available.

## Dependencies

This file depends on public SB wrappers, `ValueObject`, `ValueImpl`, data formatters, `DumpValueObjectOptions`, `Target`, `Process`, `StackFrame`, `Thread`, `ExecutionContext`, `CompilerType`, `DataExtractor`, `Scalar`, `Status`, `Stream`, and breakpoint/watchpoint internals.

## Integration Points

`SBValue` is the public API bridge for variables, expression results, synthetic children, persistent values, and watchpoint creation. It integrates with target preferences for dynamic and synthetic display, formatter subsystems for summaries and synthetic children, expression evaluation for child and arbitrary expressions, and process address fixing for pointer-like address values.

## Risks

Invalid or stale `ValueObject` roots must not escape as valid API values. Dynamic/synthetic policy must be preserved when creating child wrappers, or API clients see inconsistent object graphs. Several methods return C strings through `ConstString`; lifetime assumptions matter. Expression evaluation and watchpoint creation require a valid target/frame/process context and must surface errors rather than silently producing misleading values. The `GetExpressionPath(..., qualify_cxx_base_classes)` overload ignores the flag in this implementation, which is a compatibility risk.

## Test/Build Signals

Build signals include successful LLDB API compilation with value, formatter, expression, and watchpoint headers. Runtime signals include `SBValue` Python/API tests for invalid values, child access, summaries, dynamic/synthetic toggles, expression evaluation, raw data reads/writes, pointer dereference/address behavior, watchpoint creation, and correct `SBError` propagation.
