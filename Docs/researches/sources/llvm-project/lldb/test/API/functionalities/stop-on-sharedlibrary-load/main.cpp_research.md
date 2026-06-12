# Research: sources/llvm-project/lldb/test/API/functionalities/stop-on-sharedlibrary-load/main.cpp

## Purpose
C/C++ debuggee fixture for the `stop-on-sharedlibrary-load` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Includes: `dylib.h`, `limits.h`, `stdio.h`, `stdlib.h`, `string.h`
- Functions/symbols defined: `main`
- Global/static data: `main`
- Debugger markers: `a_dylib_handle = dylib_open(a_name); // Set a breakpoint here.`

## Control Flow
- Execution starts at `main`, then follows the fixture calls or thread/library operations until the debugger stop point is reached.
- Breakpoint comments mark source locations where tests stop or validate stack state.

## Dependencies
- Compile-time dependencies are the listed headers: `dylib.h`, `limits.h`, `stdio.h`, `stdlib.h`, `string.h`

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Dynamic loader ordering and platform library names can affect module notification tests.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
