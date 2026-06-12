# Research: sources/llvm-project/libc/include/__llvm-libc-common.h

## Purpose
This common public-header support file defines portability macros used by generated llvm-libc headers, including C/C++ linkage and exception/attribute annotations.

## Important APIs/Data Structures
Important macros include `_LLVM_LIBC_COMMON_H`, `__LLVM_LIBC__`, `__BEGIN_C_DECLS`, `__END_C_DECLS`, `__restrict`, `_Noreturn`, `_Alignas`, `_Static_assert`, `_Alignof`, `__NOEXCEPT`, `_Returns_twice`, `__LLVM_LIBC_CAST`.

## Control Flow
Generated headers include this file before public declarations. The preprocessor selects language-specific definitions so declarations can be emitted consistently for C and C++ consumers.

## Dependencies
Direct includes are none declared directly.

## Integration Points
Most generated include targets depend on this common header to share `__BEGIN_C_DECLS`, `__END_C_DECLS`, `__NOEXCEPT`, and related declaration annotations.

## Risks
Changing these macros affects a broad public-header surface. C++ exception specifications and C linkage handling are especially ABI-visible.

## Test/Build Signals
Generated-header builds across C and C++ modes validate this file. ABI/header tests should cover representative declarations that use each common macro.
