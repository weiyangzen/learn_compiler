# Research: sources/llvm-project/lldb/test/API/functionalities/step-avoids-no-debug/with-debug.c

## Purpose
C/C++ debuggee fixture for the `step-avoids-no-debug` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `stdio.h`
- Functions/symbols defined: `called_from_nodebug_actual`, `called_from_nodebug`, `main`
- Global/static data: `called_from_nodebug_actual`, `called_from_nodebug`, `main`

## Control Flow
- Execution starts at `main`, then follows the fixture calls or thread/library operations until the debugger stop point is reached.

## Dependencies
- Compile-time dependencies are the listed headers: `stdio.h`

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Small source changes can rename symbols or move breakpoint lines, invalidating test expectations.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
