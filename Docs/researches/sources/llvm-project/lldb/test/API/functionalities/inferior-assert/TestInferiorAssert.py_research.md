# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-assert/TestInferiorAssert.py

## Purpose
Exercises LLDB behavior after an inferior stops due to an assertion failure.

## Important APIs and Data Structures
`AssertingInferiorTestCase` uses `self.build`, `runCmd`, `expect`, `line_number`, `lldbutil.run_break_set_by_file_and_line`, crashed-thread helpers, register/disassemble commands, Python API process/thread checks, expression evaluation, and stepping.

## Control Flow
The test suite builds the asserting program, runs it to the assertion, verifies stop reason and backtrace, then checks registers, disassembly, Python API validity, expression access, and stepping around the assertion site.

## Dependencies
Depends on LLDB Python test APIs, the listed Makefile, and `main.c` assertion fixture.

## Integration Points
Connects inferior signal/exception handling with post-stop command, expression, register, and stepping functionality.

## Risks
Platform stop-reason strings differ, and assertion implementation details can affect whether LLDB sees a breakpoint-like trap or abort signal.

## Test and Build Signals
The tests pass when LLDB reliably stops at the assertion and remains usable afterward.
