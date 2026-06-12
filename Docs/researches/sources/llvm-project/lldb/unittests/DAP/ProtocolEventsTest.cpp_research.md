# Research: sources/llvm-project/lldb/unittests/DAP/ProtocolEventsTest.cpp

## Purpose
This test validates JSON serialization for `StoppedEventBody`, the payload used in DAP `stopped` events. It confirms required and optional stopped-event fields map to the expected wire keys.

## Important APIs/data structures
The file uses `StoppedEventBody`, `StoppedReason` values such as `eStoppedReasonBreakpoint`, `hitBreakpointIds`, optional text/description/focus/all-thread fields, LLVM JSON parsing, and `PrettyPrint`.

## Control flow
The test first serializes a body with only `reason` and compares it with expected JSON. It then populates optional fields and compares against a fuller JSON object containing `description`, `text`, `preserveFocusHint`, `allThreadsStopped`, and `hitBreakpointIds`.

## Dependencies
The test depends on `Protocol/ProtocolEvents.h`, `TestingSupport/TestUtilities.h`, LLVM JSON/error helpers, and gtest.

## Integration points
Stopped-event serialization is consumed by DAP clients to update UI state after breakpoints, steps, signals, or pauses. Optional flags influence focus behavior and client thread state assumptions.

## Risks
The test covers only breakpoint stopped reasons and serialization, not parsing or other stopped reasons. It does not verify full `Event` wrapping, only the body shape.

## Test/build signals
Passing tests indicate stable stopped-event body JSON. Failures suggest schema key drift, enum-to-string changes, or optional-field emission regressions.
