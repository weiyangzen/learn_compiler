# Research: sources/llvm-project/lldb/test/API/linux/mix-dwo-and-regular-objects/b.c

## Purpose
Inferior or fixture source for mixed split-DWARF and regular DWARF debugging. It creates the target-side symbols, state, memory layout, registers, crash, or bundle contents consumed by the corresponding LLDB API test.

## Important APIs/Data Structures
File size: 11 lines. C/C++/assembly-visible functions: g, main.

## Control Flow
Runtime starts at `main` when present, initializes the fixture state, and either stops at source markers, calls helper functions, triggers a signal/crash, loads a library, or exits with a known value. Key functions in flow: g, main. Notable source markers/comments: No named items were detected beyond the file-level contract..

## Dependencies
Linux platform behavior.

## Integration Points
Same-directory listed companions: Makefile, TestMixedDwarfBinary.py, a.c. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
the file is small, so the main risk is silent drift from companion test expectations.

## Test/Build Signals
compilation/link success through the local Makefile; normal exit status 0 is expected unless the test intentionally stops or crashes earlier.
