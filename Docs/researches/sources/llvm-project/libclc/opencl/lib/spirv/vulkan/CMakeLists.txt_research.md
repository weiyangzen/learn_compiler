# Research: sources/llvm-project/libclc/opencl/lib/spirv/vulkan/CMakeLists.txt

## Purpose
Registers Vulkan SPIR-V libclc sources, combining local conversion/store overrides with a curated generic builtin subset.

## Important APIs/Data Structures
- Important visible symbols and knobs include build/test commands: `libclc_add_sources`.

## Control Flow
CMake evaluates the file top to bottom: cache variables and helper functions are defined first, then later statements register sources, configure tests, or add subdirectories.

## Dependencies
- Depends on libclc macro definitions for generic type, vector width, address spaces, overload attributes, and matching internal `__clc_*` symbols or `libclc_add_sources` infrastructure.

## Integration Points
- Integrated by libclc OpenCL `.cl` sources or by CMake source registration for target-specific libclc libraries.

## Risks
Main risk is integration drift with the build or include path that consumes this file.

## Test/Build Signals
- Successful libclc target compilation and OpenCL builtin tests that instantiate the generated overloads are the primary signal.
