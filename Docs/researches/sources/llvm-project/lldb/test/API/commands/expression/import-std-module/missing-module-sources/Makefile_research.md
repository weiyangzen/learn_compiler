# Research: sources/llvm-project/lldb/test/API/commands/expression/import-std-module/missing-module-sources/Makefile

## Purpose
We don't have any standard include directories, so we can't parse the test_common.h header we usually inject as it includes system headers. Take the libc++ from the build directory (which will be later deleted). It declares how the listed test fixture in this directory is compiled before Python API tests drive LLDB against it.

## Important APIs/Data Structures
- `NO_TEST_COMMON_H := 1`
- `CXXFLAGS_EXTRAS = -I $(BUILDDIR)/root/usr/include/c++/v1/ -I $(BUILDDIR)/root/usr/include/ -nostdinc -nostdinc++`
- `CXX_SOURCES := main.cpp`

## Control Flow
Source variables select the local C, C++, Objective-C, or Objective-C++ fixture inputs that become the test executable. Extra flags or linker settings alter the fixture ABI, debug info, framework linkage, or threading support needed by the test. The final include delegates target construction, default rules, compiler selection, and lldb-test integration to the shared rules file.

## Dependencies
- `Makefile.rules`
- `NO_TEST_COMMON_H := 1`
- `CXXFLAGS_EXTRAS = -I $(BUILDDIR)/root/usr/include/c++/v1/ -I $(BUILDDIR)/root/usr/include/ -nostdinc -nostdinc++`

## Integration Points
This Makefile integrates with sibling files in the same test directory: `TestStdModuleSourcesMissing.py`, `main.cpp`. The Python tests assume this build recipe produces the process image, symbols, and debug information they inspect.

## Risks
- Debug-info flag choices are part of the behavior under test and can change macro/type visibility.
- Changing source variable names or omitting `Makefile.rules` would disconnect the fixture from the LLDB test harness.

## Test and Build Signals
Build signal is the presence of `NO_TEST_COMMON_H := 1; CXXFLAGS_EXTRAS = -I $(BUILDDIR)/root/usr/include/c++/v1/ -I $(BUILDDIR)/root/usr/include/ -nostdinc -nostdinc++; CXX_SOURCES := main.cpp` plus `include Makefile.rules`. Successful LLDB API execution depends on this recipe compiling without changing the expected fixture names.

## Source Notes
- Lines: 11; bytes: 404.
