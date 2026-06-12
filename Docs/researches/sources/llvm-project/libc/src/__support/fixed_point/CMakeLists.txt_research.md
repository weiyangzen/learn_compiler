# Research: sources/llvm-project/libc/src/__support/fixed_point/CMakeLists.txt

## Purpose
Declares the fixed-point support header libraries for LLVM libc's CMake build graph.

## Important APIs/Data Structures
- `add_header_library(fx_rep ...)` registers fixed-point representation metadata.
- `add_header_library(fx_bits ...)` registers bit manipulation, rounding, division, and helper operations.
- `add_header_library(sqrt ...)` registers fixed-point square-root helpers.

## Control Flow
- The file has declarative CMake control flow only; dependencies are enumerated per header library.
- Each target lists headers and exact libc support dependencies to keep build layering explicit.

## Dependencies
- Depends on stdfix macros, stdint proxy, libc CPP type traits/bit/limits, math extras, attributes, null-check, and optimization macros as required by each header.
- Targets depend on each other through local `.fx_rep` edges.

## Integration Points
- Consumed by the larger libc build to make fixed-point support available as header-only internal libraries.
- Dependency metadata controls incremental rebuilds and generated build target availability.

## Risks
- Missing dependency entries can create non-hermetic builds where headers compile only because of transitive includes.
- These targets are meaningful only when compiler fixed-point support is available in the source headers.

## Test/Build Signals
- CMake configure should create `fx_rep`, `fx_bits`, and `sqrt` header-library targets.
- Build graph tests should ensure `fx_bits` and `sqrt` receive all macro and CPP support dependencies they include.
