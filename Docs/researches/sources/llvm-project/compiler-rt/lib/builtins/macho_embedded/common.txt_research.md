# Research: sources/llvm-project/compiler-rt/lib/builtins/macho_embedded/common.txt

## Purpose
common Mach-O embedded builtin filter.

## Important APIs/Data Structures
There are no C symbols defined here; the file is build metadata consumed by CMake.

## Control Flow
lists shared integer, floating, complex, atomic, and utility builtin basenames including `int_util` and `fp_mode`.

## Dependencies
Depends on the surrounding compiler-rt Darwin/Mach-O embedded CMake packaging logic and the builtin object names listed in the manifests.

## Integration Points
Integrated by the Mach-O embedded builtins build to decide which builtin object basenames are included for each architecture/filter set.

## Risks
Risks are stale symbol basenames, missing new builtins, including unsupported objects for an embedded architecture, and CMake glob behavior hiding review of newly added filter files.

## Test/Build Signals
Build signal is a Darwin embedded compiler-rt configuration that consumes these manifests and produces the expected archive contents. Tests should inspect built archive symbol/object membership for listed and excluded builtins.
