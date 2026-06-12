# Research: sources/llvm-project/lldb/test/API/commands/expression/call-restarts/lotta-signals.c

## Purpose
C/Objective-C fixture for the `call-restarts` LLDB expression test scenario.

## Important APIs/Data Structures
- `include/import <unistd.h>`
- `include/import <stdio.h>`
- `include/import <signal.h>`
- `function sigchld_handler()`
- `function printf()`
- `function call_me()`
- `function usleep()`
- `function call_me_nosig()`
- `function main()`
- `function signal()`
- `global sigchld_no`
- `global nosig_no`
- `global weird_value`
- `global ret_val`
- `global i`
- `global result`
- `global some_value`

## Control Flow
program entry initializes the fixture state and reaches comments used as breakpoints helper functions provide callable targets or observable values for expression evaluation loops or repeated calls keep the process alive or create the state needed at the breakpoint signal/process primitives create stop reasons that LLDB expression calls must survive

## Dependencies
- `header <unistd.h>`
- `header <stdio.h>`
- `header <signal.h>`
- `POSIX process/signal APIs`

## Integration Points
The source is compiled or interpreted by sibling test harness files in the listed subset: `Makefile`, `TestCallThatRestarts.py`. Its symbols, comments, macros, and debug info are the inputs that LLDB expression, completion, formatter, or module-import tests inspect.

## Risks
- Runtime scheduling, signals, or process behavior can introduce platform-specific flakiness.

## Test and Build Signals
contains an executable `main` fixture. callable/inspectable functions include `sigchld_handler`, `printf`, `call_me`, `usleep`, `call_me_nosig`, `main`, `signal`.

## Source Notes
- Lines: 62; bytes: 899.
