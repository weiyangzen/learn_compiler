# Research: sources/llvm-project/libcxx/include/__configuration/compiler.h

## Purpose
Normalizes compiler feature macros such as compiler family, clang verification support, and builtin assumptions.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_COMPILER_H`, `_LIBCPP_COMPILER_CLANG_BASED`, `_LIBCPP_APPLE_CLANG_VER`, `_LIBCPP_CLANG_VER`, `_LIBCPP_COMPILER_GCC`, `_LIBCPP_GCC_VER`.
- The header is 52 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `defined(__apple_build_version__)`; `defined(_LIBCPP_CLANG_VER)`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Configuration mistakes are high blast-radius: they can change ABI, visibility, constexpr availability, hardening behavior, platform feature selection, or warning policy.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
