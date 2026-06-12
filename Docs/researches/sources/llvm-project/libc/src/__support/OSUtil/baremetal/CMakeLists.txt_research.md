# Research: sources/llvm-project/libc/src/__support/OSUtil/baremetal/CMakeLists.txt

## Purpose
Defines the baremetal OS utility object library.

## Important APIs/Data Structures
The target `baremetal_util` includes `io.cpp`, `exit.cpp`, and `io.h`.

## Control Flow
CMake directly adds the object library when the baremetal subdirectory is selected.

## Dependencies
It depends on common support and `cpp::string_view`.

## Integration Points
The parent OSUtil CMake aliases this target as `osutil` for baremetal builds.

## Risks
The implementation expects vendor-provided stdio and exit symbols; build success does not guarantee those symbols exist at link/runtime.

## Test/Build Signals
Baremetal link tests should provide `__llvm_libc_exit`, stdio cookies, and read/write functions.
