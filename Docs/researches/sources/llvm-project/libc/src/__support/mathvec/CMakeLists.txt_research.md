# Research: sources/llvm-project/libc/src/__support/mathvec/CMakeLists.txt

## Purpose
declares the libc math vector support header libraries for shared constants, expf utilities, and SIMD `expf`.

## Important APIs/Data Structures
The build APIs are `add_header_library(common_constants)`, `add_header_library(expf_utils)`, and `add_header_library(expf)` with dependencies on local mathvec headers, `CPP.simd`, `FPUtil.fp_bits`, and common support.

- The file is a small header with no additional local declarations beyond the API described above.

## Control Flow
CMake registers each header library in dependency order: constants first, utility lookup next, and the public vector `expf` header last.

## Dependencies
The file depends on libc's CMake `add_header_library` infrastructure and names only the mathvec/header support dependencies required by these headers.

## Integration Points
It lets other libc CMake targets depend on `.expf`, `.expf_utils`, or `.common_constants` instead of manually listing headers.

## Risks
Risks are stale dependency lists when headers gain new includes and build breakage if target names drift from the source tree.

## Test/Build Signals
Build signals are successful libc CMake configuration and target builds that consume `libc.src.__support.mathvec.expf` and its dependencies.
