# Research: sources/llvm-project/compiler-rt/lib/msan/tests/msan_loadable.cpp

## Purpose
Provides a tiny MSan-instrumented loadable shared object used by unit tests to validate dynamic loading and global-variable interactions.

## Important APIs/Data Structures
Defines a file-static `void *dso_global` and exports unmangled `extern "C" void **get_dso_global()`, which returns the address of that global.

## Control Flow
There is no complex flow: callers load the shared object, resolve `get_dso_global`, and use the returned pointer-to-global to inspect or mutate DSO state.

## Dependencies
Includes `msan/msan_interface_internal.h` and `<stdlib.h>`. It is compiled with MSan instrumentation and PIC by the test CMake file.

## Integration Points
`lib/msan/tests/CMakeLists.txt` builds this source into `libmsan_loadable.<arch><kind>.so`. Runtime tests can use it with dynamic loader interceptors and shadow handling across DSO boundaries.

## Risks
The exported function deliberately avoids C++ name mangling. If the build loses `-fPIC` or MSan instrumentation flags, it no longer validates the intended loadable-module scenario.

## Test/Build Signals
Build signal is successful creation of the `libmsan_loadable` shared object. Runtime signal comes from MSan tests that dlopen the module and access `get_dso_global`.
