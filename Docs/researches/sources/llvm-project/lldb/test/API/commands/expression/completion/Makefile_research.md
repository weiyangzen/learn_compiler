# Research: sources/llvm-project/lldb/test/API/commands/expression/completion/Makefile

## Purpose
Build harness fragment for the `completion` LLDB expression API test directory. It declares how the listed test fixture in this directory is compiled before Python API tests drive LLDB against it.

## Important APIs/Data Structures
- `CXX_SOURCES := main.cpp other.cpp`
- `CXXFLAGS += -isystem $(SRCDIR)/sys`

## Control Flow
Source variables select the local C, C++, Objective-C, or Objective-C++ fixture inputs that become the test executable. Extra flags or linker settings alter the fixture ABI, debug info, framework linkage, or threading support needed by the test. The final include delegates target construction, default rules, compiler selection, and lldb-test integration to the shared rules file.

## Dependencies
- `Makefile.rules`
- `CXXFLAGS += -isystem $(SRCDIR)/sys`

## Integration Points
This Makefile integrates with sibling files in the same test directory: `TestExprCompletion.py`, `main.cpp`, `other.cpp`. The Python tests assume this build recipe produces the process image, symbols, and debug information they inspect.

## Risks
- Changing source variable names or omitting `Makefile.rules` would disconnect the fixture from the LLDB test harness.

## Test and Build Signals
Build signal is the presence of `CXX_SOURCES := main.cpp other.cpp; CXXFLAGS += -isystem $(SRCDIR)/sys` plus `include Makefile.rules`. Successful LLDB API execution depends on this recipe compiling without changing the expected fixture names.

## Source Notes
- Lines: 5; bytes: 93.
