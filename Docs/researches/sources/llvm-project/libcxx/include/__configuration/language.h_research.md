# Research: sources/llvm-project/libcxx/include/__configuration/language.h

## Purpose
Defines language-version and language-feature macros, including constexpr/noexcept gates and char8_t compatibility.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_LANGUAGE_H`, `_LIBCPP_CXX03_LANG`, `_LIBCPP_STD_VER`, `_LIBCPP_HAS_RTTI`, `_LIBCPP_HAS_EXCEPTIONS`, `_LIBCPP_HAS_CHAR8_T`.
- The header is 60 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `defined(__cpp_rtti) && __cpp_rtti >= 199711L`; `defined(__cpp_exceptions) && __cpp_exceptions >= 199711L`; `_LIBCPP_STD_VER <= 17 || !defined(__cpp_char8_t)`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Configuration mistakes are high blast-radius: they can change ABI, visibility, constexpr availability, hardening behavior, platform feature selection, or warning policy.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
