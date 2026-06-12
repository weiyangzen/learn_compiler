# Research: sources/llvm-project/lldb/unittests/Utility/EventTest.cpp

## Purpose
Validates textual dumping of `EventDataBytes` for printable and non-printable payloads.

## Important APIs/Data Structures
Uses `EventDataBytes`, `StreamString`, and `EventDataBytes::Dump`. A helper converts dump output to `std::string`.

## Control Flow
The single test constructs byte payloads from `"foo"` and raw bytes `01 02 03`, dumps them, and compares exact output. Printable bytes render as a quoted string, while binary bytes render as space-separated hex.

## Dependencies
Depends on `lldb/Utility/Event.h`, `StreamString.h`, and GTest.

## Integration Points
Event data dumping is used in diagnostics and logging around LLDB asynchronous events.

## Risks
The output format is externally visible in tests/logs. Changing printable detection or hex formatting will break exact string comparisons.

## Test/Build Signals
Part of `UtilityTests`; failure means event byte dump formatting changed.
