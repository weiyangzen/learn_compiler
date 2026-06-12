# Research: sources/llvm-project/libcxx/include/__configuration/attributes.h

## Purpose
Defines libc++ attribute and visibility macros used throughout the library for ABI, diagnostics, constexpr hiding, nodiscard, alignment, and hardening annotations.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_ATTRIBUTES_H`, `_LIBCPP_NO_UNIQUE_ADDRESS`, `_LIBCPP_PACKED`, `_LIBCPP_PREFERRED_OVERLOAD`, `_LIBCPP_CRT_FUNC`, `_LIBCPP_EXTERN_TEMPLATE_TYPE_VIS`, `_LIBCPP_CLASS_TEMPLATE_INSTANTIATION_VIS`, `_LIBCPP_OVERRIDABLE_FUNC_VIS`, `_LIBCPP_EXPORTED_FROM_ABI`, `_LIBCPP_HIDDEN`, `_LIBCPP_TEMPLATE_DATA_VIS`, `_LIBCPP_NAMESPACE_VISIBILITY`, `_LIBCPP_VISIBILITY`, `_LIBCPP_ALWAYS_INLINE`, `_LIBCPP_EXCLUDE_FROM_EXPLICIT_INSTANTIATION`, `_LIBCPP_HARDENING_SIG`.
- The header is 468 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`, `<__configuration/hardening.h>`, `<__configuration/language.h>`, `<__configuration/utility.h>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `__has_declspec_attribute`; `__has_cpp_attribute(msvc::no_unique_address)`; `__has_attribute(__enable_if__)`; `defined(_LIBCPP_OBJECT_FORMAT_COFF)`; `defined(_LIBCPP_DISABLE_VISIBILITY_ANNOTATIONS) || (defined(__MINGW32__) && !defined(_LIBCPP_BUILDING_LIBRARY))`; `defined(__MINGW32__)`; `!defined(_LIBCPP_DISABLE_VISIBILITY_ANNOTATIONS)`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Attribute detection is compiler-sensitive; a wrong branch can leak symbols, break explicit instantiation hiding, or turn portability warnings into build failures.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
