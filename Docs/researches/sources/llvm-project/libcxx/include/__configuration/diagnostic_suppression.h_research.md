# Research: sources/llvm-project/libcxx/include/__configuration/diagnostic_suppression.h

## Purpose
Defines macros for pushing/popping diagnostics and suppressing compiler-specific warnings inside libc++ headers.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_DIAGNOSTIC_SUPPRESSION_H`, `_LIBCPP_DIAGNOSTIC_PUSH`, `_LIBCPP_DIAGNOSTIC_POP`, `_LIBCPP_CLANG_DIAGNOSTIC_IGNORED`, `_LIBCPP_GCC_DIAGNOSTIC_IGNORED`, `_LIBCPP_SUPPRESS_DEPRECATED_PUSH`, `_LIBCPP_SUPPRESS_DEPRECATED_POP`.
- The header is 45 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`, `<__configuration/compiler.h>`, `<__configuration/utility.h>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Configuration mistakes are high blast-radius: they can change ABI, visibility, constexpr availability, hardening behavior, platform feature selection, or warning policy.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
