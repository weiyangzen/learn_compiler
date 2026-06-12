# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointOptions.cpp

## Purpose

`BreakpointOptions.cpp` implements configurable behavior for breakpoints and locations: enabled state, ignore count, one-shot and auto-continue flags, conditions, callbacks, command callbacks, thread filters, serialization, and descriptions.

## Important APIs and Data Structures

- `BreakpointOptions` stores callback function/baton, command-baton flag, synchronous flag, enabled/one-shot/auto-continue flags, ignore count, `StopCondition`, optional `ThreadSpec`, inject-condition flag, and `m_set_flags`.
- `CommandData` stores user command source, script source, stop-on-error, and script interpreter language.
- `CommandBaton` wraps command data for callback execution.
- Major APIs include constructors, `CopyOverSetOptions()`, `CreateFromStructuredData()`, `SerializeToStructuredData()`, `SetCallback()`, `ClearCallback()`, `InvokeCallback()`, `SetCommandDataCallback()`, `BreakpointOptionsCallbackFunction()`, thread-spec accessors, `SetCondition()`, `GetDescription()`, and `Clear()`.

## Control Flow

Options track which fields are explicitly set so named breakpoints and serialization can copy only intentional state. Deserialization validates key types, recreates command callbacks, checks script interpreter compatibility, and rebuilds thread specs. Callback invocation runs only when the stop context synchronous phase matches the callback's synchronous flag; synchronous callbacks requested during the wrong phase suppress stopping. Command callbacks execute stored commands through the target debugger's command interpreter with immediate output/error streams.

## Dependencies

The file depends on `StoppointCallbackContext`, `Value`, `CommandInterpreter`, `CommandReturnObject`, `Process`, `Target`, `ThreadSpec`, `StringList`, `Stream`, structured data, script interpreter language conversion, and LLVM helpers.

## Integration Points

`Breakpoint` and `BreakpointLocation` use this as their shared option model. Named breakpoints copy set options from this class. Structured-data persistence depends on this schema. Command callbacks integrate breakpoint hits with LLDB command execution.

## Risks

Callback baton type tracking relies on a boolean rather than runtime type checks, and the file comments note this is unsafe if a `CommandBaton` is hidden behind a base `BatonSP`. Deserialization must reject mismatched script languages. `Clear()` calls `m_thread_spec_up.release()`, which leaks rather than resets ownership. Synchronous/asynchronous callback phase handling directly affects whether execution stops.

## Test/Build Signals

Build signals include interpreter, target, thread-spec, and structured-data linkage. Runtime signals include option copy/set-flag behavior, serialization/deserialization, command callback execution and stop-on-error behavior, script callback language mismatch errors, condition/thread-spec descriptions, callback phase behavior, and clear/reset semantics.
