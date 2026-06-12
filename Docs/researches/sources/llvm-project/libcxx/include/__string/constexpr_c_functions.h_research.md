# Research: sources/llvm-project/libcxx/include/__string/constexpr_c_functions.h

## Purpose
Provides constexpr-capable equivalents of selected C memory/string functions used by libc++ string and character traits code.

## Important APIs/Data Structures
Defines `__is_char_type`, `__constexpr_strlen`, `__constexpr_memcmp`, `__constexpr_memcmp_equal`, `__constexpr_memchr`, `__assign_trivially_copyable`, and `__constexpr_memmove`.

## Control Flow
Each function checks `__libcpp_is_constant_evaluated()`. At compile time it uses compiler builtins when supported or manual loops. At runtime it delegates to builtins such as `__builtin_strlen`, `__builtin_memcmp`, `__builtin_memchr`, and `__builtin_memmove`. `__constexpr_memmove` chooses forward or backward assignment for overlap during constant evaluation.

## Dependencies
Uses type traits for trivial comparability, bitcastability, assignability, constructibility, data size, constant evaluation, pointer range checks, `construct_at`, and `__element_count`.

## Integration Points
`char_traits` uses these helpers to make string operations constexpr while preserving efficient runtime code paths.

## Risks
The static assertions intentionally restrict use to safe trivial/object-representation cases. Padding handling in `__constexpr_memmove` uses `__datasizeof_v`, so object layout assumptions matter. Compiler-specific builtin paths must remain behaviorally identical to loop fallbacks.

## Test/Build Signals
Tests should cover constexpr and runtime paths for strlen, memcmp, equality, memchr, overlapping memmove, different but bitcastable character types, padded trivially copyable types, and unsupported-type static assertion coverage.
