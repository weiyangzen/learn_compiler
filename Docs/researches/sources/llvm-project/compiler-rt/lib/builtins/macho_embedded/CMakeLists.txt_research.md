# Research: sources/llvm-project/compiler-rt/lib/builtins/macho_embedded/CMakeLists.txt

## Purpose
CMake glue for Mach-O embedded filter files.

## Important APIs/Data Structures
There are no C symbols defined here; the file is build metadata consumed by CMake.

## Control Flow
globs all `.txt` filter manifests in the directory and installs/uses them as part of the embedded builtins packaging flow.

## Dependencies
Depends on the surrounding compiler-rt Darwin/Mach-O embedded CMake packaging logic and the builtin object names listed in the manifests.

## Integration Points
Integrated by the Mach-O embedded builtins build to decide which builtin object basenames are included for each architecture/filter set.

## Risks
Risks are stale symbol basenames, missing new builtins, including unsupported objects for an embedded architecture, and CMake glob behavior hiding review of newly added filter files.

## Test/Build Signals
Build signal is a Darwin embedded compiler-rt configuration that consumes these manifests and produces the expected archive contents. Tests should inspect built archive symbol/object membership for listed and excluded builtins.
