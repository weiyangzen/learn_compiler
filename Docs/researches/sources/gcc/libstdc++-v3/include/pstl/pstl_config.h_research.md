# Research: sources/gcc/libstdc++-v3/include/pstl/pstl_config.h

## Purpose
This header centralizes PSTL compile-time configuration. It defines versioning, backend requirements, compiler/feature detection, and the pragma/macro layer used by SIMD and diagnostics across the PSTL implementation.

## Important APIs/data structures
- Version macros `_PSTL_VERSION`, `_PSTL_VERSION_MAJOR`, `_PSTL_VERSION_MINOR`, and `_PSTL_VERSION_PATCH`.
- Backend requirement check that emits `#error` if no backend macro is set.
- Portability macros for pragmas, SIMD, scans, reductions, visibility hiding, diagnostics, and compiler capability detection.
- Feature macros such as `_PSTL_CPP17_EXECUTION_POLICIES_PRESENT`, `_PSTL_CPP14_VARIABLE_TEMPLATES_PRESENT`, `_PSTL_UDR_PRESENT`, and `_PSTL_UDS_PRESENT`.

## Control flow
- Entirely preprocessor-driven.
- Compiler/version probes determine whether SIMD pragmas, scan pragmas, and ordered monotonic pragmas expand to real directives or to nothing.
- User-configurable warnings and non-temporal store toggles are normalized into internal macros.

## Dependencies
- Depends on predefined compiler macros such as `__GNUC__`, `__clang_major__`, `_MSC_VER`, `_OPENMP`, and libstdc++ version macros.
- Supplies macros consumed directly by `unseq_backend_simd.h`, `numeric_impl.h`, and backend-selection headers.

## Integration points
- Foundational configuration layer for the entire PSTL subset.
- Controls whether execution-policy facilities are considered present and whether backend headers may compile.
- Encodes implementation workarounds for compiler-specific bugs and missing language/library features.

## Risks
- Preprocessor-heavy portability logic can silently select suboptimal or incorrect code paths on edge compiler versions.
- Backend requirement enforcement is global; misconfiguration stops the build early.
- Many behavior differences are macro-driven, so testing across only one compiler configuration gives poor coverage.

## Test/build signals
- This file is the principal build-configuration signal in the subset.
- The explicit `#error` for missing backends and the many feature-detection macros make configuration-only compile tests valuable.
- SIMD and scan pragmas being conditional implies performance behavior can change substantially by compiler version even with identical source.
