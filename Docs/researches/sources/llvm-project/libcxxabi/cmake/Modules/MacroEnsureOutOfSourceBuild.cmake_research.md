# Research: sources/llvm-project/libcxxabi/cmake/Modules/MacroEnsureOutOfSourceBuild.cmake

## Purpose
Defines a CMake guard that rejects in-source libc++abi builds.

## Important APIs/Data Structures
The only macro is `MACRO_ENSURE_OUT_OF_SOURCE_BUILD(_errorMessage)`. It compares `CMAKE_SOURCE_DIR` and `CMAKE_BINARY_DIR`.

## Control Flow
When source and binary directories are equal, it emits the caller-provided error, then raises a fatal error explaining that generated CMake files would overwrite distributed files and asking the user to delete `CMakeCache.txt` and `CMakeFiles`.

## Dependencies
Uses only core CMake commands.

## Integration Points
Included and invoked by the top-level libcxxabi `CMakeLists.txt` before normal option processing.

## Risks
The check covers exact source/binary equality, not every possible nested build directory that might still be undesirable. The macro name is legacy and globally scoped.

## Test/Build Signals
An in-source configure fails immediately with a fatal CMake diagnostic. Out-of-source builds proceed silently.
