# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/break_in_loaded_dylib/Makefile

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/break_in_loaded_dylib/Makefile` is the local LLDB API-test build recipe for LLDB breakpoint behavior. It declares the fixture sources and build knobs consumed by `Makefile.rules`.

## Important APIs/data structures
- Build variables: CXX_SOURCES := main.cpp; USE_LIBDL := 1; DYLIB_ONLY=YES DYLIB_CXX_SOURCES=b.cpp DYLIB_NAME=lib_b.
- Includes shared rules: include Makefile.rules.
- Custom recipes: "$(MAKE)" -f $(MAKEFILE_RULES) \.

## Control Flow
- The LLDB test harness invokes make in this directory; variables are set first, then the shared `Makefile.rules` expands them into compile/link steps.

## Dependencies
- Depends on the common LLDB API test make infrastructure named by the include line.
- Depends on fixture source declarations: CXX_SOURCES := main.cpp; DYLIB_ONLY=YES DYLIB_CXX_SOURCES=b.cpp DYLIB_NAME=lib_b.

## Integration Points
- Integrates the adjacent source/test files with the LLDB API build system and supplies the executable or library that Python tests load.

## Risks
- Risk is mainly accidental mismatch between declared fixture sources and the Python test expectations.

## test/build signals
- Successful fixture compilation/linking is the primary build signal.
- Downstream pass/fail comes from the Python test file in the same directory exercising the built artifact.
