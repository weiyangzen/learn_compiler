# Research: sources/llvm-project/lldb/examples/python/disasm.py

## Purpose
This standalone example demonstrates basic LLDB Python API use: create a target, set a breakpoint on a function, launch synchronously, disassemble the stopped function or symbol, print registers, and optionally continue or kill the process.

## Important APIs/Data Structures
`disassemble_instructions(insts)` prints an `SBInstructionList`. The main script uses `SBDebugger.Create`, `SetAsync(False)`, `CreateTargetWithFileAndArch`, `BreakpointCreateByName`, `LaunchSimple`, `SBProcess` state, `SBThread`, `SBFrame`, `SBFunction`, `SBSymbol`, and register `SBValueList` iteration.

## Control Flow
Argument parsing accepts either `disasm.py executable-image` or `disasm.py -n name executable-image`. The script creates a target, sets a breakpoint on the chosen function name, launches in the current working directory, and if stopped, walks to thread 0/frame 0. It prefers function debug-info instructions and falls back to symbol-table instructions. It prints register sets and waits for user input before continuing or killing the inferior.

## Dependencies
The script depends on LLDB Python bindings plus `os` and `sys`. It expects to be run as a standalone Python script with `PYTHONPATH` configured to LLDB's Python package.

## Integration Points
It is not registered as an LLDB command. It is an external client of LLDB's public SB API and an example for target/process/thread/frame/register traversal.

## Risks
The script performs work at import-time and launches an inferior process. It assumes thread 0/frame 0 are the desired stop location and does not handle breakpoint creation or launch failures deeply. The variable name `next` shadows the built-in. User input makes it unsuitable for unattended tests.

## Test/Build Signals
There are no automated tests. A manual smoke test is running it against a simple executable with a `main` function and checking that it prints a breakpoint hit, disassembly, registers, and final process state after continuing.
