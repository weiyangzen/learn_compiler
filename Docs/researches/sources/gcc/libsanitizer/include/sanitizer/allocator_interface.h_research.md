# Research: sources/gcc/libsanitizer/include/sanitizer/allocator_interface.h

## Purpose
Declares the public allocator-introspection and hook API shared by sanitizer runtimes such as ASan, TSan, and MSan. It lets instrumented programs or tools query allocation ownership/size and attach malloc/free callbacks.

## Important APIs/data structures
The interface groups into four areas. Introspection: `__sanitizer_get_estimated_allocated_size`, `__sanitizer_get_ownership`, `__sanitizer_get_allocated_begin`, `__sanitizer_get_allocated_size`, and `_fast`. Memory accounting: current allocated bytes, heap size, free bytes, and unmapped bytes. Hooks: weak `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, and `__sanitizer_ignore_free_hook`. Hook installation: `__sanitizer_install_malloc_and_free_hooks`. Maintenance: `__sanitizer_purge_allocator`.

## Control flow
This is a pure declaration header. Typical use is query-after-allocation or runtime-startup registration of chained hooks. The comments define ordering: installed hook pairs run after the weak hooks, and installation is only intended before other threads start.

## Dependencies
Includes `sanitizer/common_interface_defs.h` for calling-convention macros and shared public definitions, plus `<stddef.h>`. No sanitizer-private headers are exposed here, which is consistent with this file being public ABI.

## Integration points
Implemented by sanitizer allocators and consumed by external tooling, test programs, and custom memory diagnostics. The hook semantics are important integration points for fuzzers, profilers, or embedders that want allocation notifications without relying on platform weak-symbol behavior alone.

## Risks
The comments explicitly note limited thread safety for hook installation. The API surface is also allocator-specific in subtle ways: for example, `__sanitizer_purge_allocator` is currently ASan-only, and some counters describe reserved allocator state rather than exact user-visible memory.

## Test/build signals
This header is primarily an ABI contract, so successful compilation from C and C++ callers is the main build signal. The documented startup-only installation requirement and fixed maximum hook-chain depth are notable behavioral constraints that tests should exercise in allocator-owning runtimes.
