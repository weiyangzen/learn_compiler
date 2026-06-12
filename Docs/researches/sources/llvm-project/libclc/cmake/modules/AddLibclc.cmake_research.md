# Research: sources/llvm-project/libclc/cmake/modules/AddLibclc.cmake

## Purpose
Defines the core CMake functions that assemble libclc builtin object libraries, linked bitcode/SPIR-V outputs, archives, and install rules.

## Important APIs/Data Structures
Important entry points/data structures are CMake functions `libclc_add_sources`, `libclc_set_source_options`, `libclc_add_builtin_library`, `libclc_add_library`.

## Control Flow
Control flow starts in helper functions: source registration deduplicates by basename, builtin-library creation adds an object target and descends into source directories, and final library creation links object/static inputs before producing optimized bitcode or SPIR-V outputs.

## Dependencies
It depends on CMake target/source properties and libclc cache variables; the `llvm-link`, `opt`, and optional `llvm-spirv` tool targets; the configured CLC compiler; architecture and target-family selection variables.

## Integration Points
It integrates with the top-level libclc CMake build by populating object-library sources, target-specific overrides, compiler rules, generated artifacts, or installable device libraries.

## Risks
Primary risks are source ordering and basename deduplication affect target-specific override behavior.

## Test/Build Signals
Build signals include successful CMake configure, object-library population for the intended target, generated `.bc`/`.spv` outputs, and install rules containing both the optimized device artifact and archive.
