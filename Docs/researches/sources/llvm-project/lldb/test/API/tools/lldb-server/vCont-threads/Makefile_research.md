# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/vCont-threads/Makefile

## Purpose
- Defines the build recipe fragment for the adjacent LLDB API test directory.

## Important APIs/Data Structures
- Build variables: CFLAGS_EXTRAS := -D__STDC_LIMIT_MACROS -D__STDC_FORMAT_MACROS, ENABLE_THREADS := YES, CXX_SOURCES := main.cpp.
- Explicit rules/targets: CFLAGS_EXTRAS := -D__STDC_LIMIT_MACROS -D__STDC_FORMAT_MACROS, ENABLE_THREADS := YES, CXX_SOURCES := main.cpp.

## Control Flow
- The LLDB test harness includes this Makefile, expands source/library variables, and delegates common compile/link behavior to shared `Makefile.rules`.

## Dependencies
- Includes: include Makefile.rules.
- Source variables must correspond to files in the same test directory.

## Integration Points
- Integrated by `self.build()` calls in neighboring Python tests; build artifacts are then launched, attached, or loaded by LLDB.

## Risks
- Incorrect `C_SOURCES`, `CXX_SOURCES`, dylib variables, or include paths will surface as setup failures before debugger assertions run.

## Test and Build Signals
- Build success is the main signal; Python tests consume the produced executable or shared library artifacts.
