# Research: sources/llvm-project/lldb/test/API/commands/expression/macros/Makefile

## Purpose
GCC produces incorrect .debug_macro section when "-include" option is used: https://gcc.gnu.org/bugzilla/show_bug.cgi?id=93075. It declares how the listed test fixture in this directory is compiled before Python API tests drive LLDB against it.

## Important APIs/Data Structures
- `CXX_SOURCES := main.cpp`
- `DEBUG_INFO_FLAG = -g3 -gdwarf-5`
- `NO_TEST_COMMON_H := 1`

## Control Flow
Source variables select the local C, C++, Objective-C, or Objective-C++ fixture inputs that become the test executable. Extra flags or linker settings alter the fixture ABI, debug info, framework linkage, or threading support needed by the test. The final include delegates target construction, default rules, compiler selection, and lldb-test integration to the shared rules file.

## Dependencies
- `Makefile.rules`
- `DEBUG_INFO_FLAG = -g3 -gdwarf-5`
- `NO_TEST_COMMON_H := 1`

## Integration Points
This Makefile integrates with sibling files in the same test directory: `TestMacros.py`, `macro1.h`, `macro2.h`, `main.cpp`. The Python tests assume this build recipe produces the process image, symbols, and debug information they inspect.

## Risks
- Debug-info flag choices are part of the behavior under test and can change macro/type visibility.
- Changing source variable names or omitting `Makefile.rules` would disconnect the fixture from the LLDB test harness.

## Test and Build Signals
Build signal is the presence of `CXX_SOURCES := main.cpp; DEBUG_INFO_FLAG = -g3 -gdwarf-5; NO_TEST_COMMON_H := 1` plus `include Makefile.rules`. Successful LLDB API execution depends on this recipe compiling without changing the expected fixture names.

## Source Notes
- Lines: 10; bytes: 236.
