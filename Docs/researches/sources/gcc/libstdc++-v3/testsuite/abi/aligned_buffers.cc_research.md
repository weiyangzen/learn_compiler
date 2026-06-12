# Research: sources/gcc/libstdc++-v3/testsuite/abi/aligned_buffers.cc

## Purpose
- ABI-oriented compile-time check that libstdc++ uninitialized-storage helper types preserve the alignment requirements of the wrapped object type.

## Important APIs/Data Structures
- Uses `__gnu_cxx::__aligned_membuf<T>` and `__gnu_cxx::__aligned_buffer<T>` from `<ext/aligned_buffer.h>`.
- Defines helper aliases `membuf` and `objbuf`, constexpr predicates `check_alignof_membuf`/`check_alignof_objbuf`, and sample types including `alignas(128) X`.

## Control Flow
- Entirely compile-time: `static_assert` checks evaluate for primitive, pointer, ordinary struct, and over-aligned struct cases.
- `check_alignof_objbuf` branches on `_GLIBCXX_INLINE_VERSION` to account for ABI namespace mode differences.

## Dependencies
- Depends on `<ext/aligned_buffer.h>` and compiler support for C++11 `alignof`, alias templates, and `alignas`.
- Uses GCC-specific `__alignof__` alongside standard `alignof`.

## Integration Points
- Validates internal storage helpers used throughout containers and allocator-aware components when they hold raw uninitialized storage.
- The `_GLIBCXX_INLINE_VERSION` conditional connects the test directly to libstdc++ ABI mode selection.

## Risks
- Focuses only on alignment, not size, aliasing, lifetime, or placement-new behavior.
- ABI-mode conditional means failures may differ between versioned and non-versioned namespace builds.

## Test/Build Signals
- `dg-do compile { target c++11 }` and `static_assert` usage show this is a pure compile-time ABI contract check.
