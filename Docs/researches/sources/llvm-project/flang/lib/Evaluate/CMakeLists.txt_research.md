# Research: sources/llvm-project/flang/lib/Evaluate/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `FortranEvaluate` library, optional math-library integration for folding, quadmath support, precompiled headers, link dependencies, and generated OpenACC/OpenMP dependencies.

## Important APIs and Data Structures

- `LIBPGMATH_DIR` optionally locates `pgmath` and enables `LINK_WITH_LIBPGMATH`.
- `check_library_exists(quadmath sinq ...)` detects quadmath support and defines `HAS_QUADMATHLIB` when enabled.
- `add_flang_library(FortranEvaluate ...)` lists all Evaluate source files and link dependencies.
- `PRECOMPILE_HEADERS` enumerates common Evaluate headers used to speed builds.
- `LINK_LIBS` includes `FortranSupport`, `FortranDecimal`, `FortranParser`, optional `pgmath`, and optional `quadmath`.

## Control Flow

CMake first checks for optional `pgmath` and only enables it for compilers whose C99 complex support is acceptable. It then probes for quadmath when `FLANG_INCLUDE_QUADMATH_H` is set. Finally it creates the `FortranEvaluate` target from expression, folding, type, shape, intrinsic, and support sources, attaches required LLVM support components, and records generated table dependencies.

## Dependencies

The library depends on Flang support, decimal conversion, parser infrastructure, LLVM Support, optional libpgmath, optional libquadmath, and generated `acc_gen` and `omp_gen` targets. The source list also shows that Evaluate depends internally on folding, characteristics, checking, formatting, host runtime wrappers, and type/shape utilities.

## Integration Points

`FortranEvaluate` is the central semantic expression and constant-folding library consumed by other Flang front-end components. Optional `pgmath` and `quadmath` change which host math routines can participate in constant folding. Precompiled headers cover the main public Evaluate interfaces used across the library.

## Risks

Optional library detection changes compile definitions globally for this directory, so stale configuration can alter folding coverage or ABI expectations. The `pgmath` path suppresses C99 extension warnings when supported, which may hide portability issues in affected builds. Missing sources in the target list can cause unresolved symbols only when particular templates or folding paths are instantiated.

## Test and Build Signals

Build output should show `FortranEvaluate` compiling all listed sources and linking against the selected optional libraries. Configure logs should report whether `pgmath` was found and whether quadmath support was enabled. Folding tests involving complex math, high-precision real intrinsics, OpenACC/OpenMP generated references, and precompiled-header builds are the most relevant signals.
