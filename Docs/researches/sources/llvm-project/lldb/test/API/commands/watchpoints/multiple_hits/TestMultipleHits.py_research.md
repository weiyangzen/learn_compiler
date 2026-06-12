# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multiple_hits/TestMultipleHits.py

## Purpose
This LLDB API test checks that LLDB handles a single inferior instruction that triggers more than one watchpoint.

## Important APIs/Data Structures
The main class is `MultipleHitsTestCase`. It uses `createTestTarget`, `BreakpointCreateByName`, `LaunchSimple`, `lldbutil.get_stopped_thread`, `SBFrame.FindValue`, `SBValue.GetChildAtIndex`, `SBValue.Watch`, `SBError`, `process.Continue`, and stop-reason assertions.

## Control Flow
The test builds the fixture, creates a target, breaks at `main`, launches, finds the global `buf`, installs two read/write watchpoints on children separated by the target address byte size, continues, and verifies the process stops for a watchpoint.

## Dependencies
Depends on `lldb`, LLDB test decorators, `TestBase`, `lldbutil`, and the adjacent C++ fixture.

## Integration Points
Integrated as an LLDB watchpoint API test. It depends on `main.cpp` providing a wide aligned store into `buf` so both watched regions are touched by one instruction.

## Risks
- Skips document known Linux issues on ARM, AArch64, and PowerPC64LE plus watchOS behavior.
- Architecture-specific inline assembly in the fixture controls whether the test actually exercises multiple hits.
- Watchpoint resource limits can affect setup on constrained targets.

## Test and Build Signals
- C++ fixture builds and launches.
- Two `SBValue.Watch` calls succeed.
- Continuing from `main` stops with `lldb.eStopReasonWatchpoint`.
