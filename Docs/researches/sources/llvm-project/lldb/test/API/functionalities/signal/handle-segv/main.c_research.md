# Research: sources/llvm-project/lldb/test/API/functionalities/signal/handle-segv/main.c

## Purpose
C/C++ debuggee fixture for the `signal / handle-segv` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `sys/mman.h`, `signal.h`, `stdio.h`, `unistd.h`
- Functions/symbols defined: `handler`, `main`
- Global/static data: `main`

## Control Flow
- Execution starts at `main`, then follows the fixture calls or thread/library operations until the debugger stop point is reached.
- Signal or crash behavior is intentional and drives debugger stop handling.

## Dependencies
- Compile-time dependencies are the listed headers: `sys/mman.h`, `signal.h`, `stdio.h`, `unistd.h`

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Signal disposition differs by platform and can change stop reasons.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
