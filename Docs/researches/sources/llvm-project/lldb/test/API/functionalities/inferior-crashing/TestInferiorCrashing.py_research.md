# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/TestInferiorCrashing.py

## Purpose
Tests LLDB command and Python API behavior after an inferior segfaults.

## Important APIs and Data Structures
`CrashingInferiorTestCase` uses `self.build`, `runCmd`, `expect`, `line_number`, breakpoint helpers, crashed-thread helpers, `lldbplatformutil.check_first_register_readable`, expression evaluation, and `lldb.eStopReasonException`.

## Control Flow
The tests launch the crashing program, verify platform-specific stop reason and backtrace location, then exercise Python API state, register reads, and expression evaluation after the crash.

## Dependencies
Depends on LLDB test APIs, the local Makefile, and the listed crashing `main.c`.

## Integration Points
Covers post-crash stability of command interpreter, SB API, register context, and expression parser.

## Risks
Stop reason text varies across Darwin, Linux/FreeBSD, and other platforms; expected-failure decorators document known platform gaps.

## Test and Build Signals
Passing means exactly one crashed thread is detected and LLDB remains functional after the fault.
