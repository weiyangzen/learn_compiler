# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_interface.h

## Purpose
This header re-declares the public sanitizer allocator interface used across runtimes and external consumers. It is an ABI-facing declaration file rather than an implementation file.

## Important APIs/data structures
- Size/ownership queries: `__sanitizer_get_estimated_allocated_size`, `__sanitizer_get_ownership`, `__sanitizer_get_allocated_begin`, `__sanitizer_get_allocated_size`, `__sanitizer_get_allocated_size_fast`.
- Heap statistics: `__sanitizer_get_current_allocated_bytes`, `__sanitizer_get_heap_size`, `__sanitizer_get_free_bytes`, `__sanitizer_get_unmapped_bytes`.
- Hook installation and weak hooks: `__sanitizer_install_malloc_and_free_hooks`, `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, `__sanitizer_ignore_free_hook`.
- Optional maintenance hooks: `__sanitizer_purge_allocator` and `__sanitizer_print_memory_profile`.

## Control flow
There is no implementation logic here. The declarations define the externally visible ABI surface that implementations elsewhere must satisfy.

## Dependencies
It includes `sanitizer_internal_defs.h` and imports `__sanitizer::uptr` into the global scope for the C ABI declarations.

## Integration points
This header is the bridge between allocator internals and any code that wants to query or hook sanitizer-managed allocations. LSan itself uses lower-level allocator APIs, but the broader runtime ecosystem depends on these declarations staying stable.

## Risks
Any ABI drift between these declarations and the real implementations will show up as link-time or runtime breakage that may be hard to diagnose. The weak hooks also make behavior dependent on link composition.

## Test/build signals
This is interface-only code, so compatibility tests and link-time checks matter more than unit logic. The presence of both “fast” and full allocation-size queries, plus hook installation, indicates the expected breadth of ABI coverage.
