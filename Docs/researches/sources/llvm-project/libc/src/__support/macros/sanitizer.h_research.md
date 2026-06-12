# Research: sources/llvm-project/libc/src/__support/macros/sanitizer.h

## Purpose
Defines convenient sanitizer detection and memory poison/unpoison macros for libc internals.

## Important APIs/Data Structures
- `LIBC_HAS_ADDRESS_SANITIZER` and `LIBC_HAS_MEMORY_SANITIZER` are defined when compiler features indicate ASan/MSan.
- `MSAN_UNPOISON(addr, size)` unpoisons memory under MSan and no-ops otherwise.
- `ASAN_POISON_MEMORY_REGION` and `ASAN_UNPOISON_MEMORY_REGION` call ASan interface functions or no-op when ASan is absent.

## Control Flow
- ASan detection uses `LIBC_HAS_FEATURE(address_sanitizer)` or `__SANITIZE_ADDRESS__`.
- MSan unpoisoning is skipped during constant evaluation.
- No-sanitizer builds preserve argument evaluation through `(void)(addr), (void)(size)` no-ops for ASan macros.

## Dependencies
- Depends on config for `LIBC_HAS_FEATURE`.
- Includes sanitizer runtime headers only when the relevant sanitizer is detected.

## Integration Points
- Used by memory/allocator utilities to keep sanitizer shadow state consistent after manual memory operations.
- Provides portable no-op fallbacks so call sites do not need sanitizer-specific preprocessor branches.

## Risks
- MSan and ASan interface headers must be available when compiler feature macros are set.
- Skipping MSan unpoison in constant evaluation is necessary but makes constexpr/runtime behavior intentionally different.

## Test/Build Signals
- Builds should be tested with no sanitizer, ASan, MSan, and compiler-defined `__SANITIZE_ADDRESS__` configurations.
- Runtime sanitizer tests should verify custom memory initialization does not produce false positives.
