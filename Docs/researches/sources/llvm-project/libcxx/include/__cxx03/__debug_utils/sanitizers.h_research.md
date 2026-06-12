# Research: sources/llvm-project/libcxx/include/__cxx03/__debug_utils/sanitizers.h

## Purpose
`sanitizers.h` declares libc++'s AddressSanitizer container annotation hooks and wraps them in allocator-aware helper functions.

## Important APIs/Data Structures
It declares external sanitizer functions for contiguous and double-ended contiguous containers when ASan is enabled. It defines `__asan_annotate_container_with_allocator`, `__annotate_double_ended_contiguous_container`, and `__annotate_contiguous_container`.

## Control Flow
When ASan is disabled, helpers only silence unused parameters. When enabled, helpers check allocator opt-in and non-null storage, then call the corresponding sanitizer runtime function. The contiguous helper also skips annotation during constant evaluation.

## Dependencies
It depends on libc++ config, integral constants, constant-evaluation traits, and ASan runtime symbols when ASan support is active.

## Integration Points
Vector, string, deque-like, and other contiguous container implementations use these helpers to poison/unpoison unused capacity and catch out-of-bounds accesses under ASan.

## Risks
Incorrect storage boundaries can poison valid elements or leave invalid capacity unpoisoned. Custom allocators can opt out, so tests must account for allocator trait behavior. Runtime symbols must be available in ASan builds.

## Test/Build Signals
Build signals include compiling with and without ASan. Runtime tests should verify container overflow detection, allocator opt-out behavior, double-ended annotations, null-storage no-ops, and no annotation during constant evaluation.
