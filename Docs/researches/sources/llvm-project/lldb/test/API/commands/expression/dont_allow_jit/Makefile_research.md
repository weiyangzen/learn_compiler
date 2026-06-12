# Research: sources/llvm-project/lldb/test/API/commands/expression/dont_allow_jit/Makefile

## Purpose
Build harness fragment for the `dont_allow_jit` LLDB expression API test directory. It declares how the listed test fixture in this directory is compiled before Python API tests drive LLDB against it.

## Important APIs/Data Structures
- `C_SOURCES := main.c`
- `CFLAGS_EXTRAS := -std=c99`

## Control Flow
Source variables select the local C, C++, Objective-C, or Objective-C++ fixture inputs that become the test executable. The final include delegates target construction, default rules, compiler selection, and lldb-test integration to the shared rules file.

## Dependencies
- `Makefile.rules`

## Integration Points
This Makefile integrates with sibling files in the same test directory: `TestAllowJIT.py`, `main.c`. The Python tests assume this build recipe produces the process image, symbols, and debug information they inspect.

## Risks
- Changing source variable names or omitting `Makefile.rules` would disconnect the fixture from the LLDB test harness.

## Test and Build Signals
Build signal is the presence of `C_SOURCES := main.c; CFLAGS_EXTRAS := -std=c99` plus `include Makefile.rules`. Successful LLDB API execution depends on this recipe compiling without changing the expected fixture names.

## Source Notes
- Lines: 5; bytes: 70.
