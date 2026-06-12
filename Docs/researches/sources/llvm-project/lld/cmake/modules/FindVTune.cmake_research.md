# Research: sources/llvm-project/lld/cmake/modules/FindVTune.cmake

## Purpose
Implements CMake discovery for Intel VTune's `ittnotify` headers and library.

## Important APIs/Data Structures
Exports `VTune_FOUND`, `VTune_INCLUDE_DIRS`, and `VTune_LIBRARIES`. Uses candidate installation directories, pointer-size-dependent `lib64` or `lib32`, `find_path`, `find_library`, and `find_package_handle_standard_args`.

## Control Flow
CMake checks environment-specified and default Windows VTune paths for `ittnotify.h`, chooses a library subdirectory based on `CMAKE_SIZEOF_VOID_P`, then looks for `libittnotify` near the include root or known install roots.

## Dependencies
Depends on CMake's package discovery machinery and VTune installation environment variables.

## Integration Points
Used by build configurations that optionally enable profiling/instrumentation support requiring VTune ITT notifications.

## Risks
Hard-coded legacy VTune paths may miss newer installs. Cross-compiles can make `CMAKE_SIZEOF_VOID_P` an imperfect proxy for the library directory.

## Test/Build Signals
CMake configure output is the main signal: it should report found or not found cleanly without breaking builds where VTune is absent.
