# Research: sources/llvm-project/flang/lib/Optimizer/CMakeLists.txt

## Purpose

This `CMakeLists.txt` is the top-level build dispatcher for Flang optimizer libraries. It does not define targets directly; it registers optimizer subdirectories in build order.

## Important APIs and Data Structures

- The file consists of `add_subdirectory` calls for `Analysis`, `Builder`, `CodeGen`, `Dialect`, `HLFIR`, `OpenACC`, `OpenMP`, `Passes`, `Support`, and `Transforms`.
- The implicit data structure is the optimizer library/module graph as organized by CMake subdirectories.

## Control Flow

CMake processes this file and descends into each listed optimizer component. Each subdirectory owns its own target definitions, dependencies, generated-table dependencies, and link libraries.

## Dependencies

The file depends on the existence of the listed subdirectories and their own `CMakeLists.txt` files. It also depends on the parent LLVM/Flang CMake infrastructure that defines `add_flang_library` and related commands used below these directories.

## Integration Points

This file is the integration point that makes optimizer components visible to the overall Flang build. The listed `Builder` and `CodeGen` subdirectories contain several other files in this work item, including runtime builder wrappers and `BoxedProcedure.cpp`.

## Risks

Removing or renaming a subdirectory entry can silently drop an optimizer component from the build. Adding a new optimizer component requires adding it here or ensuring it is included by another listed subdirectory. Ordering can matter if subdirectories define generated headers or targets consumed by later directories.

## Test and Build Signals

Build signals are CMake configure success and generation of all optimizer component targets. A failure to include a needed subdirectory would surface as missing targets, missing generated headers, or linker failures in downstream Flang tools and libraries.
