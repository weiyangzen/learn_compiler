# Research: sources/llvm-project/libcxx/include/__configuration/hardening.h

## Purpose
Selects libc++ hardening mode and assertion categories, mapping configuration flags to `_LIBCPP_ASSERT_*` behavior.

## Important APIs and Data Structures
- Important callable surface includes `fails`, `possible`.
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_HARDENING_H`, `_LIBCPP_HARDENING_MODE_NONE`, `_LIBCPP_HARDENING_MODE_FAST`, `_LIBCPP_HARDENING_MODE_EXTENSIVE`, `_LIBCPP_HARDENING_MODE_DEBUG`, `_LIBCPP_HARDENING_MODE`, `_LIBCPP_ASSERTION_SEMANTIC_HARDENING_DEPENDENT`, `_LIBCPP_ASSERTION_SEMANTIC_IGNORE`, `_LIBCPP_ASSERTION_SEMANTIC_OBSERVE`, `_LIBCPP_ASSERTION_SEMANTIC_QUICK_ENFORCE`, `_LIBCPP_ASSERTION_SEMANTIC_ENFORCE`, `_LIBCPP_ASSERTION_SEMANTIC`.
- The header is 216 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`, `<__configuration/experimental.h>`, `<__configuration/language.h>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `defined(_LIBCPP_ENABLE_ASSERTIONS)`; `defined(_LIBCPP_ENABLE_HARDENED_MODE)`; `defined(_LIBCPP_ENABLE_SAFE_MODE)`; `defined(_LIBCPP_ENABLE_DEBUG_MODE)`; `defined(_LIBCPP_ASSERTION_SEMANTIC)`; `!_LIBCPP_HAS_EXPERIMENTAL_LIBRARY`; `defined(_LIBCPP_CXX03_LANG)`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Hardening selection changes runtime assertion behavior and ABI-visible assumptions. Invalid combinations are diagnosed here to prevent inconsistent library builds.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
