# Research: sources/llvm-project/lldb/test/API/functionalities/step-avoids-no-debug/without-debug.c

## Purpose
C/C++ debuggee fixture for the `step-avoids-no-debug` LLDB API test. It creates the runtime state, call stack, signal, library load, or breakpoint location that the Python test inspects.

## Important APIs/Data Structures
- Functions/symbols defined: `no_debug_caller_intermediate`, `no_debug_caller`
- Global/static data: `no_debug_caller_intermediate`, `no_debug_caller`

## Control Flow
- Control enters through exported/helper functions called by companion fixtures or linked libraries.

## Dependencies
- No explicit includes are present; dependencies are limited to compiler/runtime defaults and linked companion objects.

## Integration Points
- Built by the same-directory makefile or lldbsuite defaults and loaded as the debuggee program/library for the Python API test.

## Risks
- Small source changes can rename symbols or move breakpoint lines, invalidating test expectations.

## Test and Build Signals
- Build success with the configured C/C++ compiler is required; runtime success is measured by the paired LLDB Python test hitting expected symbols, lines, or stop reasons.
