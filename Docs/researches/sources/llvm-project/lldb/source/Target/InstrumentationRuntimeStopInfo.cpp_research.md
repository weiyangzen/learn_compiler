# Research: sources/llvm-project/lldb/source/Target/InstrumentationRuntimeStopInfo.cpp

## Purpose
Implements a `StopInfo` subclass for instrumentation-runtime stops, preserving human-readable descriptions and structured extended data while suggesting a useful user stack frame.

## Important APIs/data structures
`InstrumentationRuntimeStopInfo` stores `m_description` and `m_extended_info`. `CreateStopReasonWithInstrumentationData` is the factory. `GetSuggestedStackFrameIndex` skips sanitizer runtime frames.

## Control flow
The factory creates the stop info for a thread with additional structured data. Suggested-frame lookup starts at parent frame index one, walks up to 128 frames, and returns the first frame whose module filename does not start with Darwin sanitizer prefix `libclang_rt.`.

## Dependencies
Uses `StopInfo`, `Thread`, `StackFrame`, `Module`, `InstrumentationRuntime`, and `StructuredData`.

## Integration points
Runtime plugins use this stop reason when sanitizer or instrumentation metadata explains why execution stopped. Stack display can use the suggested frame.

## Risks
Runtime-frame skipping is Darwin-sanitizer-specific and filename-based. If module info is missing, the method returns no suggestion. The loop returns `stack_idx` after max-depth exhaustion, which can be past the last valid frame.

## Test/build signals
Signals include sanitizer stop-description tests, extended-info tests, and suggested-stack-frame tests with sanitizer runtime frames.
