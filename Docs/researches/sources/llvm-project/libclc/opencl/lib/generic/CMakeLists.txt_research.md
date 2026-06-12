# Research: sources/llvm-project/libclc/opencl/lib/generic/CMakeLists.txt

## Purpose
Registers the generic OpenCL builtin source list and marks native math functions with approximate-function compile options.

## Important APIs/Data Structures
Important entry points/data structures are CMake commands `libclc_add_sources`, `libclc_set_source_options`.

## Control Flow
Control flow is declarative: conditional architecture or OS checks add subdirectories first, then `libclc_add_sources` registers target-specific source files for the active builtin target.

## Dependencies
It depends on CMake target/source properties and libclc cache variables.

## Integration Points
It integrates with the top-level libclc CMake build by populating object-library sources, target-specific overrides, compiler rules, generated artifacts, or installable device libraries.

## Risks
Primary risks are NaN propagation and signed-zero handling are easy to regress; source ordering and basename deduplication affect target-specific override behavior.

## Test/Build Signals
Build signals include successful CMake configure, object-library population for the intended target, generated `.bc`/`.spv` outputs, and install rules containing both the optimized device artifact and archive.
