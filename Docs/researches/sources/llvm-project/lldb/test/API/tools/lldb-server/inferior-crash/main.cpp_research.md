# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/inferior-crash/main.cpp

## Purpose
- Acts as an inferior program for lldb-server gdb-remote protocol tests, providing deterministic process, thread, signal, memory, or library behavior.
- Defined functions include main.

## Important APIs/Data Structures
- Functions: main.
- External/library calls observed: strstr, abort.

## Control Flow
- Execution enters `main`, sets up the fixture state, optionally prints synchronization/oracle output, then exits or waits for the debugger-controlled event.
- The program intentionally triggers a signal/crash path to let lldb-server report stop or exit packets.

## Dependencies
- Includes: cstdlib, cstring, iostream.
- Compiled by the adjacent LLDB test Makefile or harness using directory-local source variables.

## Integration Points
- Launched by Python gdb-remote tests as the inferior whose stdout, process state, and signals are observed through lldb-server packets.

## Risks
- Signal semantics vary by platform, so this fixture is coupled to test decorators and expected stop reasons.

## Test and Build Signals
- Build signal is successful compilation of this source as part of its directory test target.
- Exit status or controlled stop state is used by the parent Python or shell test.
