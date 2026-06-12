# Research: sources/llvm-project/libc/cmake/modules/CheckCompilerFeatures.cmake

## Purpose
This module detects compiler language/builtin feature support and exposes feature booleans for libc builds.

## Important APIs/Data Structures
It defines `ALL_COMPILER_FEATURES`, `CPU_ONLY_COMPILER_FEATURES`, `compiler_supports()`, and an internal `_intersection()` helper. It sets variables such as `LIBC_TYPES_HAS_FLOAT16`, `LIBC_TYPES_HAS_FLOAT128`, `LIBC_COMPILER_HAS_FIXED_POINT`, and builtin availability flags.

## Control Flow
The module sorts feature names, loops over feature-specific check sources, chooses compile/link options for each feature, hardcodes GPU feature availability where try-compiling CUDA would be undesirable, records available features, sets CMake booleans/definitions, resets try-compile mode, and checks support for selected compiler flags.

## Dependencies
It depends on check source files under `cmake/modules/compiler_features`, `try_compile`, `check_cxx_compiler_flag`, libc compile-option variables, and target OS/architecture booleans.

## Integration Points
Later compile-option rules consume the booleans to add builtin macros and flags for math, float types, fixed point, vector types, and standard-library isolation.

## Risks
Feature detection can differ between native and cross builds. For builtins and float16 conversion it links with `-nostdlib` to avoid hidden runtime calls, so missing linker support can change results. GPU availability is intentionally hardcoded.

## Test/Build Signals
CMake prints `Compiler features available: ...` and sets feature variables that downstream targets can inspect.
