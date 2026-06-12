# Research: sources/llvm-project/flang/include/flang/Support/OpenMP-features.h

## Purpose
Provides a helper to define the `_OPENMP` preprocessor macro value for a selected OpenMP version.

## Important APIs/Data Structures
`setOpenMPMacro(int version, FortranPredefinitions &predefinitions)` appends a `("_OPENMP", value)` pair to a caller-provided predefinition container.

## Control Flow
A switch maps OpenMP version integers to date values: 3.1, 4.0, 4.5, 5.0, 5.1, 5.2, and 6.0. Unknown/default values fall back to OpenMP 3.1's `201107`.

## Dependencies
Template-only header with no includes. It assumes the container supports `emplace_back(const char *, const char *)`.

## Integration Points
Used by frontend preprocessing/scanning setup when OpenMP is enabled, so source conditionals see the correct `_OPENMP` value.

## Risks
Version mappings must track OpenMP specification dates. The default fallback may hide unsupported version values by defining an old macro instead of failing.

## Test/Build Signals
Tests should compile/preprocess OpenMP sources under different `-fopenmp-version` values and verify `_OPENMP` expansion.
