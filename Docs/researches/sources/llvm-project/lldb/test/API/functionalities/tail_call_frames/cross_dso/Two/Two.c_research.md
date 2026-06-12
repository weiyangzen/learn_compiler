# Research: sources/llvm-project/lldb/test/API/functionalities/tail_call_frames/cross_dso/Two/Two.c

## Purpose
C/C++ debuggee fixture for the `tail_call_frames / cross_dso / Two` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `shared.h`
- Functions/symbols defined: `tail_called_in_b_from_b`, `tail_called_in_b_from_a`
- Global/static data: `x`
- Debugger markers: `++x; // break here`

## Control Flow
- Control enters through exported/helper functions called by companion fixtures or linked libraries.
- Breakpoint comments mark source locations where tests stop or validate stack state.

## Dependencies
- Compile-time dependencies are the listed headers: `shared.h`
- Uses the local `shared.h` contract for cross-file or cross-library tail-call fixtures.

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Optimization and debug-info generation must preserve tail-call metadata expected by LLDB.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
