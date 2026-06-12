# Research: sources/llvm-project/libcxxabi/src/fallback_malloc.h

## Purpose
`fallback_malloc.h` declares libc++abi's allocation wrapper functions that use normal allocation first and fall back to an emergency allocator implemented in `fallback_malloc.cpp`.

## Important APIs/Data Structures
The header declares four hidden functions in namespace `__cxxabiv1`:

`__aligned_malloc_with_fallback(size_t size)` allocates aligned memory from the normal allocator or fallback heap.

`__calloc_with_fallback(size_t count, size_t size)` allocates zero-initialized memory from the normal allocator or fallback heap.

`__aligned_free_with_fallback(void *ptr)` frees memory allocated by the aligned wrapper, dispatching fallback pointers back to the emergency heap.

`__free_with_fallback(void *ptr)` frees memory allocated by calloc/plain fallback paths, also dispatching fallback pointers correctly.

The declarations use `_LIBCXXABI_HIDDEN` from `__cxxabi_config.h` to keep the symbols internal to libc++abi's ABI surface.

## Control Flow
There is no runtime control flow in the header. It provides declarations and include guards. Runtime behavior is implemented in `fallback_malloc.cpp`.

## Dependencies
The header includes `__cxxabi_config.h` for visibility/configuration macros and `<stddef.h>` for `size_t`.

## Integration Points
libc++abi source files include this header when they need allocation helpers that can survive ordinary allocation failure. Callers are expected to pair allocations with the matching fallback-aware free wrapper rather than directly calling `free`.

The declarations must stay synchronized with the definitions in `fallback_malloc.cpp`.

## Risks
Mispaired allocation/free calls can bypass fallback detection or use the wrong underlying deallocator for aligned memory. The header's comments are brief, so callers must know which wrapper corresponds to their allocation path.

Changing visibility, namespace, or signatures would affect internal libc++abi integration and any translation units expecting these hidden symbols.

## Test/Build Signals
Build success verifies that `__cxxabi_config.h` provides `_LIBCXXABI_HIDDEN` and that definitions in `fallback_malloc.cpp` match the declarations. Runtime allocation tests should include both normal-allocation and forced-fallback paths and pair each allocation API with its corresponding free API.
