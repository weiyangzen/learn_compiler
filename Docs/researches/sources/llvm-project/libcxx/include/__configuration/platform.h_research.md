# Research: sources/llvm-project/libcxx/include/__configuration/platform.h

## Purpose
Detects platform capabilities and declares target-platform feature macros consumed by the rest of libc++.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_PLATFORM_H`, `_LIBCPP_OBJECT_FORMAT_ELF`, `_LIBCPP_OBJECT_FORMAT_MACHO`, `_LIBCPP_OBJECT_FORMAT_COFF`, `_LIBCPP_OBJECT_FORMAT_WASM`, `_LIBCPP_OBJECT_FORMAT_XCOFF`, `_LIBCPP_GLIBC_PREREQ`, `_LIBCPP_LITTLE_ENDIAN`, `_LIBCPP_BIG_ENDIAN`.
- The header is 57 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`, `<features.h>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `defined(__ELF__)`; `(defined(__linux__) || defined(__AMDGPU__) || defined(__NVPTX__)) && __has_include(<features.h>)`; `defined(__GLIBC_PREREQ)`.

## Integration Points
Platform feature macros flow into threading, filesystem, localization, and availability decisions throughout libc++.

## Risks
Configuration mistakes are high blast-radius: they can change ABI, visibility, constexpr availability, hardening behavior, platform feature selection, or warning policy.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
