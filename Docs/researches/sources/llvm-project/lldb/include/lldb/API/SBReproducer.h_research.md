# Research: sources/llvm-project/lldb/include/lldb/API/SBReproducer.h

## Purpose
`SBReproducer` exposes LLDB reproducer capture, replay, and generation controls. `SBReplayOptions` configures replay verification and version checking.

## Important APIs/Data Structures
`SBReplayOptions` provides `SetVerify`, `GetVerify`, `SetCheckVersion`, and `GetCheckVersion`. `SBReproducer` has static `Capture`, `Replay`, `PassiveReplay`, `Finalize`, `GetPath`, `SetAutoGenerate`, `Generate`, and `SetWorkingDirectory` APIs.

## Control Flow
Clients start capture or replay through static methods, optionally configure replay behavior, finalize capture, query generated path, and control automatic reproducer generation.

## Dependencies
Includes `SBDefines.h`; relies on reproducer mode/path/options internals defined outside this header.

## Integration Points
Integrates with debugger startup/shutdown, command replay, test infrastructure, and bug-report generation.

## Risks
Reproducer APIs affect global process state. Version mismatch, capture directory permissions, and partial finalization can make reproducers unusable.

## Test/Build Signals
Tests should cover capture path creation, replay with verify/check-version options, passive replay, finalize idempotence, auto-generate toggling, and working-directory selection.
