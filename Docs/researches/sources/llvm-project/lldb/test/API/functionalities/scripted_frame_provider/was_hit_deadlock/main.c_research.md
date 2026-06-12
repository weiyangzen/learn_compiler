# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/was_hit_deadlock/main.c

## Purpose
C/C++ debuggee fixture for the `scripted_frame_provider / was_hit_deadlock` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `stdio.h`
- Functions/symbols defined: `increment`, `target_func`, `main`
- Global/static data: `g_value`, `increment`, `target_func`, `main`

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
