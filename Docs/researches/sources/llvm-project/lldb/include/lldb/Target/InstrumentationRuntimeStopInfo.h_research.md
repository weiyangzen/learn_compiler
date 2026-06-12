# Research: sources/llvm-project/lldb/include/lldb/Target/InstrumentationRuntimeStopInfo.h

## Purpose
`InstrumentationRuntimeStopInfo.h` declares a `StopInfo` subclass for stops reported by instrumentation runtimes, such as sanitizer traps with additional structured data.

## Important APIs/Data Structures
`InstrumentationRuntimeStopInfo` derives from `StopInfo`. It overrides `GetStopReason` to return `lldb::eStopReasonInstrumentation`, `GetSuggestedStackFrameIndex`, `GetDescription`, and `DoShouldNotify`. The static factory `CreateStopReasonWithInstrumentationData` constructs a stop reason from a thread, description string, and `StructuredData::ObjectSP`.

## Control Flow
Concrete creation is forced through the private constructor and public static factory. Once attached to a thread stop, callers query the stop reason, description, suggested frame, and notification behavior. `DoShouldNotify` always returns true.

## Dependencies
The header depends on `<string>`, `StopInfo`, and `StructuredData`.

## Integration Points
It integrates with `InstrumentationRuntime`, thread stop handling, UI stop descriptions, and any code that consumes additional structured runtime data through stop info.

## Risks
Suggested-frame logic can affect which stack frame users see first. Description lifetime and structured-data ownership are constructor responsibilities in the implementation. Always notifying may be correct for runtime diagnostics but can be noisy if misused.

## Test/Build Signals
Tests should verify stop reason classification, description retrieval, frame suggestion behavior for inlined and non-inlined stacks, notification behavior, and correct factory construction.
