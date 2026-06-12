# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTrace/subtleFrames/Makefile

## Purpose
Defines the build recipe for the `subtleFrames` test directory so LLDB test infrastructure can compile the local fixture with the intended language, threading, library, and linker settings.

## Important APIs/Data Structures
Build variables: `CXX_SOURCES := main.cpp`, `USE_LIBCPP := 1`.
Includes/targets: `include Makefile.rules`.

## Control Flow
The LLDB test build system reads these variables, compiles the listed sources, applies optional flags/libraries, then falls through to `Makefile.rules` for standard build/test targets.

## Dependencies
- `include Makefile.rules`
- build variables: `CXX_SOURCES := main.cpp`
- build variables: `USE_LIBCPP := 1`

## Integration Points
Feeds the LLDB API test make harness for the adjacent lldb-dap Python tests; source variable names select C or C++ compilation and optional runtime features.

## Risks
Changing source variables, linker flags, or included rules can silently change debug-info shape and invalidate neighboring tests.

## Test and Build Signals
- A successful signal is that `Makefile.rules` can build the declared sources and produce the expected artifact names for adjacent tests.
