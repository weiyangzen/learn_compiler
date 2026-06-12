# Research: sources/llvm-project/lldb/test/API/functionalities/tail_call_frames/cross_object/main.c

## Purpose
C/C++ debuggee fixture for the `tail_call_frames / cross_object` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `shared.h`
- Functions/symbols defined: `helper`, `main`
- Global/static data: `main`

## Control Flow
- Execution starts at `main`, then follows the fixture calls or thread/library operations until the debugger stop point is reached.

## Dependencies
- Compile-time dependencies are the listed headers: `shared.h`
- Uses the local `shared.h` contract for cross-file or cross-library tail-call fixtures.

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Optimization and debug-info generation must preserve tail-call metadata expected by LLDB.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
