# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-changed/Makefile

## Purpose
Build recipe for the inferior-changed test's first executable version.

## Important APIs and Data Structures
Sets `C_SOURCES := main.c` and includes shared `Makefile.rules`.

## Control Flow
The Python test first builds this crashing version, then rebuilds with a dictionary selecting `main2.c`.
That two-build sequence is what lets the test verify whether LLDB refreshes executable contents and debug information after the file on disk changes.

## Dependencies
Depends on `main.c`, optional override to `main2.c`, and LLDB test make rules.

## Integration Points
Supports testing whether LLDB notices that the inferior executable changed during a session.
It must cooperate with the harness artifact layout so the second build overwrites the same executable identity that the debugger previously loaded.

## Risks
Timestamp-sensitive reload behavior means build output timing and selected source must remain predictable.

## Test and Build Signals
The build signal is a valid `a.out` first from `main.c`, then from `main2.c` after rebuild.
