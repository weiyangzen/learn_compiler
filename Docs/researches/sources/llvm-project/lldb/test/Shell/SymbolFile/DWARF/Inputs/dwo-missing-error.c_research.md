# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/dwo-missing-error.c

## Purpose
This minimal C fixture is used by tests that need an executable with split-DWARF references where a `.dwo` file may be missing.

## Important APIs/Data Structures
The only function is `main`, returning `0`. Its simplicity keeps focus on debug-file lookup and diagnostic behavior rather than program semantics.

## Control Flow
Execution would immediately return success. In tests, the program is usually inspected rather than run.

## Dependencies
It depends on the compiler/test harness creating split DWARF or manipulating `.dwo` availability around this source. The source itself has no external dependencies.

## Integration Points
It integrates with LLDB DWARF tests that validate errors or warnings when referenced DWO debug information cannot be found.

## Risks
The source is so small that compilers may emit minimal debug info. Tests must compile with options that create the missing-DWO scenario.

## Test and Build Signals
Useful signals are successful compilation and a clear LLDB diagnostic about the missing `.dwo`, not any runtime behavior from `main`.
