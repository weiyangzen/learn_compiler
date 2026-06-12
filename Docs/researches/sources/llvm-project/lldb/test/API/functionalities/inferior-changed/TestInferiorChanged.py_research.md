# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-changed/TestInferiorChanged.py

## Purpose
Tests that LLDB reloads an inferior executable after it changes during an active debugging session.

## Important APIs and Data Structures
`ChangedInferiorTestCase` uses `self.build`, dictionary build overrides, `setTearDownCleanup`, `runCmd`, `lldbutil.get_crashed_threads`, line-number lookup, and file/line breakpoints.

## Control Flow
The test builds `main.c`, runs and observes a crash, waits to force a timestamp change, rebuilds using `main2.c`, kills/re-runs the process, verifies the crash is gone, and sets a breakpoint in the new source.

## Dependencies
Depends on LLDB test build machinery and the listed `main.c` and `main2.c` fixtures.

## Integration Points
Covers executable timestamp/module reload detection and breakpoint resolution after rebuild.

## Risks
Filesystem timestamp granularity is explicitly handled with a sleep; removing it can make reload behavior nondeterministic.

## Test and Build Signals
Passing means the first run crashes, the rebuilt executable does not, and LLDB resolves a breakpoint in `main2.c`.
