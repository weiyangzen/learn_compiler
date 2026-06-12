# Research: sources/llvm-project/lldb/test/API/functionalities/stop-on-sharedlibrary-load/Makefile

## Purpose
Build recipe for the `stop-on-sharedlibrary-load` LLDB API test fixture. It tells the lldbsuite make harness which sources, libraries, and generated artifacts are needed for this scenario.

## Important APIs/Data Structures
- Build variables/rules: `CXX_SOURCES := main.cpp`, `USE_LIBDL := 1`, `include Makefile.rules`, `"$(MAKE)" -f $(MAKEFILE_RULES) \`, `DYLIB_ONLY=YES DYLIB_CXX_SOURCES=a.cpp DYLIB_NAME=load_a`, `"$(MAKE)" -f $(MAKEFILE_RULES) \`, `DYLIB_ONLY=YES DYLIB_CXX_SOURCES=b.cpp DYLIB_NAME=load_b`

## Control Flow
- The test harness invokes this makefile, expands source and linker variables, builds any dynamic libraries or executables, then hands the artifacts to the Python test.

## Dependencies
- Includes `Makefile.rules`, the external lldbsuite build harness file referenced by this makefile but not inspected here.
- Uses `CXX_SOURCES` to declare build inputs or options.
- Uses `DYLIB_CXX_SOURCES` to declare build inputs or options.
- Uses `USE_LIBDL` to declare build inputs or options.

## Integration Points
- Discovered by lldbsuite when the corresponding Python API test calls `self.build()` or otherwise requests fixture construction.

## Risks
- Build variable changes can silently alter which fixture code is tested.
- Shared-library rules are sensitive to platform library naming and loader behavior.

## Test and Build Signals
- Successful build of declared objects/libraries/executables is the direct signal; the paired Python test supplies behavioral assertions.
