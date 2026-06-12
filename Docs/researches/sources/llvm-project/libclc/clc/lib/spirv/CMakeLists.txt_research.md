# Research: sources/llvm-project/libclc/clc/lib/spirv/CMakeLists.txt

## Purpose
Registers SPIR-V libclc sources and conditionally descends into target-OS-specific source directories such as Vulkan.

## Important APIs/Data Structures
Important entry points/data structures are CMake commands `if`, `add_subdirectory`, `endif`, `libclc_add_sources`.

## Control Flow
Control flow is declarative: conditional architecture or OS checks add subdirectories first, then `libclc_add_sources` registers target-specific source files for the active builtin target.

## Dependencies
It depends on CMake target/source properties and libclc cache variables; architecture and target-family selection variables.

## Integration Points
It integrates with the top-level libclc CMake build by populating object-library sources, target-specific overrides, compiler rules, generated artifacts, or installable device libraries.

## Risks
Primary risks are source ordering and basename deduplication affect target-specific override behavior.

## Test/Build Signals
Build signals include successful CMake configure, object-library population for the intended target, generated `.bc`/`.spv` outputs, and install rules containing both the optimized device artifact and archive.
