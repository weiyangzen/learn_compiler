# Research: sources/llvm-project/libcxx/include/__configuration/availability.h

## Purpose
Defines platform availability annotation macros for features whose deployment support differs from compile-time support.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_AVAILABILITY_H`, `_LIBCPP_HAS_VENDOR_AVAILABILITY_ANNOTATIONS`, `_LIBCPP_INTRODUCED_IN_LLVM_22`, `_LIBCPP_INTRODUCED_IN_LLVM_22_ATTRIBUTE`, `_LIBCPP_INTRODUCED_IN_LLVM_21`, `_LIBCPP_INTRODUCED_IN_LLVM_21_ATTRIBUTE`, `_LIBCPP_INTRODUCED_IN_LLVM_20`, `_LIBCPP_INTRODUCED_IN_LLVM_20_ATTRIBUTE`, `_LIBCPP_INTRODUCED_IN_LLVM_19`, `_LIBCPP_INTRODUCED_IN_LLVM_19_ATTRIBUTE`, `_LIBCPP_INTRODUCED_IN_LLVM_18`, `_LIBCPP_INTRODUCED_IN_LLVM_18_ATTRIBUTE`, `_LIBCPP_INTRODUCED_IN_LLVM_16`, `_LIBCPP_INTRODUCED_IN_LLVM_16_ATTRIBUTE`, `_LIBCPP_INTRODUCED_IN_LLVM_15`, `_LIBCPP_INTRODUCED_IN_LLVM_15_ATTRIBUTE`.
- The header is 300 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__configuration/compiler.h>`, `<__configuration/language.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `defined(_LIBCPP_BUILDING_LIBRARY) || defined(_LIBCXXABI_BUILDING_LIBRARY) ||                                       \`; `!_LIBCPP_HAS_VENDOR_AVAILABILITY_ANNOTATIONS`; `(defined(__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__) && __ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__ < 260000) ||       \`; `(defined(__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__) && __ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__ < 150400) ||       \`; `(defined(__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__) && __ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__ < 150000) ||       \`; `(defined(__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__) && __ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__ < 140000) ||       \`; `(defined(__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__) && __ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__ < 130300) ||   \`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Availability annotations must match deployment reality. Over-annotating hides valid APIs; under-annotating permits links against unavailable runtime symbols.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
