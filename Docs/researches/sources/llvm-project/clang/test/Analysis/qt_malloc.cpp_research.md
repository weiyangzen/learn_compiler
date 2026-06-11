# Research: sources/llvm-project/clang/test/Analysis/qt_malloc.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/qt_malloc.cpp`
Purpose: no-diagnostics regression test ensuring the malloc/leak modeling understands Qt ownership-transfer APIs. New `QEvent` and slot-object allocations are intentionally not diagnosed after passing them into Qt posting/connection helpers.

Important symbols/configuration: `send`, `connect`, and `singleShot` allocate objects and immediately hand them to `postEvent`, `connectImpl`, or `singleShotImpl`. The test is minimal because absence of warnings is the behavior under test.

Dependencies/integration role: depends on `Inputs/qt-simulator.h` and checkers `unix.Malloc` and `cplusplus`. It encodes analyzer API modeling that these Qt APIs assume ownership of heap objects.

Risks/study notes: if simulator signatures or ownership summaries drift, this file will start producing leaks. Useful mainly as a canary for Qt-specific modeling rather than core symbolic behavior.
