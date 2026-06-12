# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/basic-block-sections.c

## Purpose
C source counterpart for basic-block-section unwind tests.

## Important APIs/Data Structures
Defines `bar`, `foo`, and `main`, with a branch/call shape that can be split into separate machine-function fragments by the parent build.

## Control Flow
`main` calls `foo`; `foo` conditionally calls or returns via `bar` depending on the exact source. The parent test controls compiler flags to produce split sections.

## Dependencies
Depends on compiler support for basic block sections or split-machine-function related flags in the parent test.

## Integration Points
Provides readable source provenance for tests that validate LLDB unwinding and line/symbol mapping after code splitting.

## Risks
Optimization changes can remove the intended control-flow shape. Parent flags are essential to preserve the scenario.

## Test/Build Signals
No local RUN lines; parent unwind tests build and inspect the resulting binary.
