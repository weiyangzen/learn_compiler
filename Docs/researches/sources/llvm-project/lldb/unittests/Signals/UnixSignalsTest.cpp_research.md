# Research: sources/llvm-project/lldb/unittests/Signals/UnixSignalsTest.cpp

## Purpose
This file tests `UnixSignals` table behavior, per-signal policy mutation/reset, signal description formatting, version tracking, and filtered signal lists.

## Important APIs/Data Structures
`TestSignals` derives from `UnixSignals`, clears defaults, adds signals 2, 4, 8, and 16 with stop/notify/suppress defaults, and adds code descriptions for signal 16 with print options `Address`, `Bounds`, and `Sender`. `ExpectEqArrays` compares filtered signal vectors.

## Control Flow
Tests validate iteration order, resetting selected policy fields and all fields, `GetSignalInfo`, string lookup, detailed description formatting for unknown codes, fault addresses, sender PID/UID, and bounds violations. `VersionChange` checks mutation increments the version. `GetFilteredSignals` exercises optional filters for suppress, stop, and notify.

## Dependencies
Dependencies include `lldb/Target/UnixSignals.h`, LLVM `formatv`, GoogleTest, strings, and LLDB signal constants.

## Integration Points
`UnixSignals` drives debugger behavior when deciding whether delivered Unix signals stop, notify, or pass through to the inferior process.

## Risks
The test uses a small synthetic table, so platform default signal sets are not covered. Exact description strings are sensitive to user-facing formatting changes.

## Test/Build Signals
Passing tests signal that signal lookup, policy state, diagnostics, versioning, and filtering remain consistent for the core `UnixSignals` abstraction.
