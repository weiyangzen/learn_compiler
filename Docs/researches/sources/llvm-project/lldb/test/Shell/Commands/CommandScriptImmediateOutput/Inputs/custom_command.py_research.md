# Research: sources/llvm-project/lldb/test/Shell/Commands/CommandScriptImmediateOutput/Inputs/custom_command.py

## Purpose
Provides Python command callbacks that exercise LLDB `SBCommandReturnObject.SetImmediateOutputFile`, including immediate output to stdout and to a caller-selected file mode. It is part of the LLDB shell-test corpus and has 21 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
Python APIs/classes: functions `split`, `command_function`, `write_file`; classes none found. The LLDB API surface is `SBCommandReturnObject.SetImmediateOutputFile`, plus callback parameters `debugger`, `exe_ctx`, `result`, and `internal_dict`.

## Control Flow
LLDB imports the module, invokes the named command or stop-hook callback, and the callback writes through LLDB's result/stream object before returning control to the command interpreter.

## Dependencies
Python scripting support in LLDB.

## Integration Points
Integrates with LLDB command-shell coverage, especially command parsing, scripted commands, disassembly, image lookup, source listing, and module section display.

## Risks
The callback signatures depend on LLDB's Python API; output buffering and file-mode behavior are part of what the tests observe.

## Test and Build Signals
No direct `RUN` line is present; validation is indirect through tests that include or build this fixture.
