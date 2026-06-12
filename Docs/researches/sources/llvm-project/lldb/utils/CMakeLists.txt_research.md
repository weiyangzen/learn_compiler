# Research: sources/llvm-project/lldb/utils/CMakeLists.txt

## Purpose
Registers LLDB utility subdirectories built from this part of the tree.

## Important APIs/Data Structures
add_subdirectory(lit-cpuid), add_subdirectory(lldb-dotest).

## Control Flow
CMake unconditionally descends into lit-cpuid and lldb-dotest utility directories.

## Dependencies
Depends on those subdirectories having valid CMakeLists and required build options.

## Integration Points
Hooks utility executables/scripts into the LLDB build.

## Risks
TableGen is not added here in this file, so its inclusion is controlled elsewhere. Any failure in these subdirectories affects the LLDB utils configuration.

## Test/Build Signals
Configuration signal is successful traversal into both utility subdirectories.
