# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_process/baz.cpp

## Purpose
C/C++ debuggee fixture for the `scripted_process` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `baz.h`, `math.h`
- Functions/symbols defined: `baz`
- Global/static data: `baz`
- Debugger markers: `return k; // break here`

## Control Flow
- Control enters through exported/helper functions called by companion fixtures or linked libraries.
- Breakpoint comments mark source locations where tests stop or validate stack state.

## Dependencies
- Compile-time dependencies are the listed headers: `baz.h`, `math.h`

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Small source changes can rename symbols or move breakpoint lines, invalidating test expectations.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
