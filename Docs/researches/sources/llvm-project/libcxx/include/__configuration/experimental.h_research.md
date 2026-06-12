# Research: sources/llvm-project/libcxx/include/__configuration/experimental.h

## Purpose
Defines whether libc++ experimental-library support is enabled based on configuration and compiler feature flags.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_EXPERIMENTAL_H`, `_LIBCPP_ENABLE_EXPERIMENTAL`, `_LIBCPP_HAS_EXPERIMENTAL_LIBRARY`, `_LIBCPP_HAS_EXPERIMENTAL_PSTL`, `_LIBCPP_HAS_EXPERIMENTAL_TZDB`, `_LIBCPP_HAS_EXPERIMENTAL_SYNCSTREAM`, `_LIBCPP_HAS_EXPERIMENTAL_HARDENING_OBSERVE_SEMANTIC`, `_LIBCPP_HAS_EXPERIMENTAL_OPTIONAL_ITERATOR`.
- The header is 39 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `__has_feature(experimental_library)`; `defined(_LIBCPP_ENABLE_EXPERIMENTAL) || defined(_LIBCPP_BUILDING_LIBRARY)`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Configuration mistakes are high blast-radius: they can change ABI, visibility, constexpr availability, hardening behavior, platform feature selection, or warning policy.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
