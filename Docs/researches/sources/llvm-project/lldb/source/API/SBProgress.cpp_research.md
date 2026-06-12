# Research: sources/llvm-project/lldb/source/API/SBProgress.cpp

## Purpose
`SBProgress.cpp` implements public progress reporting for external API clients, backed by LLDB's RAII `Progress` event mechanism.

## Important APIs/data structures
`SBProgress` owns `std::unique_ptr<lldb_private::Progress>` in `m_opaque_up`. Constructors create indeterminate or total-units progress events associated with an `SBDebugger`. APIs include move construction, `Increment`, `Finalize`, and `ref`.

## Control flow
Construction creates a `Progress` with origin `eExternal` and no minimum report time. `Increment` returns early after finalization and otherwise forwards amount plus optional description. `Finalize` resets the unique pointer, relying on `Progress` destruction to emit the end event.

## Dependencies
Dependencies include `Progress`, `SBDebugger`, optional total/report fields, and instrumentation.

## Integration points
This API lets scripts and external clients emit progress events into the debugger's event/reporting system.

## Risks
`ref()` dereferences without checking `m_opaque_up`, so it must not be called after `Finalize`. Finalization semantics are tied to destructor behavior of `Progress`. Move-only behavior means copied progress objects are not supported in this implementation.

## Test/build signals
Tests should cover progress begin/end events, increments with and without descriptions, total-units progress, finalization idempotence for later `Increment`, and debugger association. Build signals include `Progress` constructor signature changes.
