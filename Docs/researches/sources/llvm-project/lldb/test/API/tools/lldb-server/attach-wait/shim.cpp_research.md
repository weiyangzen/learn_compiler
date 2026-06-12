# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/attach-wait/shim.cpp

## Purpose
- Acts as an inferior program for lldb-server gdb-remote protocol tests, providing deterministic process, thread, signal, memory, or library behavior.
- Defined functions include main.

## Important APIs/Data Structures
- Functions: main.
- External/library calls observed: lldb_enable_attach, execvp, perror.

## Control Flow
- Execution enters `main`, sets up the fixture state, optionally prints synchronization/oracle output, then exits or waits for the debugger-controlled event.

## Dependencies
- Includes: attach.h, cstdio, unistd.h.
- Compiled by the adjacent LLDB test Makefile or harness using directory-local source variables.

## Integration Points
- Launched by Python gdb-remote tests as the inferior whose stdout, process state, and signals are observed through lldb-server packets.

## Risks
- Risk is mostly fixture drift: small source edits can move line breakpoints, rename symbols, or change expected process output.

## Test and Build Signals
- Build signal is successful compilation of this source as part of its directory test target.
- Exit status or controlled stop state is used by the parent Python or shell test.
