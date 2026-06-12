# Research: sources/llvm-project/libc/src/__support/macros/properties/compiler.h

## Purpose
Detects the active compiler family and version for libc preprocessor configuration.

## Important APIs/Data Structures
- Defines `LIBC_COMPILER_IS_CLANG` and `LIBC_COMPILER_CLANG_VER` for Clang.
- Defines `LIBC_COMPILER_IS_GCC` and `LIBC_COMPILER_GCC_VER` for GCC excluding Clang.
- Defines `LIBC_COMPILER_IS_MSVC`, `LIBC_COMPILER_MSVC_VER`, and x86/x64 MSVC macros for MSVC.

## Control Flow
- Detection order checks Clang first, then GCC when not Clang, then MSVC when not Clang.
- Version macros are normalized to major*100 + minor for Clang/GCC.

## Dependencies
- No includes; depends only on predefined compiler macros.

## Integration Points
- Used by attributes, optimization, sanitizer, and config headers for feature workarounds.
- Provides the common compiler vocabulary for CMake-declared property targets.

## Risks
- Clang-cl may define MSVC compatibility macros, so the explicit `!defined(__clang__)` MSVC guard is important.
- Future compilers are unsupported unless they intentionally define compatible macros or downstream code handles no compiler macro.

## Test/Build Signals
- Preprocessor tests should confirm macro sets under Clang, GCC, MSVC, and clang-cl.
- Version-threshold tests should validate normalized version arithmetic.
