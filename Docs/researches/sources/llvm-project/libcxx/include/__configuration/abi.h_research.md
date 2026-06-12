# Research: sources/llvm-project/libcxx/include/__configuration/abi.h

## Purpose
Defines libc++ ABI configuration switches that select alternate layouts, symbol behavior, and compatibility knobs.

## Important APIs and Data Structures
- Configuration macros defined here include `_LIBCPP___CONFIGURATION_ABI_H`, `_LIBCPP_ABI_ITANIUM`, `_LIBCPP_ABI_MICROSOFT`, `_LIBCPP_ABI_ITANIUM_WITH_ARM_DIFFERENCES`, `_LIBCPP_ABI_BITSET_VECTOR_BOOL_CONST_SUBSCRIPT_RETURN_BOOL`, `_LIBCPP_ABI_ALTERNATE_STRING_LAYOUT`, `_LIBCPP_ABI_ATOMIC_WAIT_NATIVE_BY_SIZE`, `_LIBCPP_ABI_ENABLE_SHARED_PTR_TRIVIAL_ABI`, `_LIBCPP_ABI_ENABLE_UNIQUE_PTR_TRIVIAL_ABI`, `_LIBCPP_ABI_FIX_CITYHASH_IMPLEMENTATION`, `_LIBCPP_ABI_FIX_UNORDERED_CONTAINER_SIZE_TYPE`, `_LIBCPP_ABI_INCOMPLETE_TYPES_IN_DEQUE`, `_LIBCPP_ABI_IOS_ALLOW_ARBITRARY_FILL_VALUE`, `_LIBCPP_ABI_NO_COMPRESSED_PAIR_PADDING`, `_LIBCPP_ABI_NO_FILESYSTEM_INLINE_NAMESPACE`, `_LIBCPP_ABI_NO_ITERATOR_BASES`.
- The header is 137 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
The file is preprocessor control flow: configuration-site values, compiler/platform probes, and feature macros are normalized before other libc++ headers consume them.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config_site>`, `<__configuration/compiler.h>`, `<__configuration/platform.h>`.
- Notable gates are `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`; `defined(_WIN32) && defined(_MSC_VER)`; `defined(__FreeBSD__)`; `defined(_LIBCPP_ABI_NO_ITERATOR_BASES) && !defined(_LIBCPP_ABI_NO_REVERSE_ITERATOR_SECOND_MEMBER)`; `defined(_LIBCPP_ABI_MICROSOFT) && !defined(_LIBCPP_ABI_NO_COMPRESSED_PAIR_PADDING)`; `defined(_LIBCPP_COMPILER_CLANG_BASED)`; `defined(__APPLE__)`; `defined(__i386__) || defined(__x86_64__)`.

## Integration Points
It is part of the root configuration layer used transitively by nearly every listed header through `<__config>` or direct configuration includes.

## Risks
Every macro in this file is an ABI contract. Flipping a default changes layout, symbol names, or compatibility behavior across the whole library.

## Test/Build Signals
Build signals are matrix-oriented: multiple compilers, language modes, platforms, visibility settings, hardening modes, and vendor availability settings must preprocess and compile cleanly.
