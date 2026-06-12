# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/Makefile

## Purpose
Defines the build recipe for the `lldb-server` test directory so LLDB test infrastructure can compile the local fixture with the intended language, threading, library, and linker settings.

## Important APIs/Data Structures
Build variables: `CFLAGS_EXTRAS := -D__STDC_LIMIT_MACROS -D__STDC_FORMAT_MACROS`, `ENABLE_THREADS := YES`, `CXX_SOURCES := main.cpp`, `MAKE_DSYM :=NO`.
Includes/targets: `include Makefile.rules`.

## Control Flow
The LLDB test build system reads these variables, compiles the listed sources, applies optional flags/libraries, then falls through to `Makefile.rules` for standard build/test targets.

## Dependencies
- `include Makefile.rules`
- build variables: `CFLAGS_EXTRAS := -D__STDC_LIMIT_MACROS -D__STDC_FORMAT_MACROS`
- build variables: `ENABLE_THREADS := YES`
- build variables: `CXX_SOURCES := main.cpp`
- build variables: `MAKE_DSYM :=NO`

## Integration Points
Builds the shared lldb-server inferior fixture used by remote protocol tests, enabling threads and disabling dSYM generation as required by the suite.

## Risks
Changing source variables, linker flags, or included rules can silently change debug-info shape and invalidate neighboring tests.

## Test and Build Signals
- A successful signal is that `Makefile.rules` can build the declared sources and produce the expected artifact names for adjacent tests.
