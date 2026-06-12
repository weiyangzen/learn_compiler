# Research: sources/gcc/libstdc++-v3/src/c++98/bitmap_allocator.cc

## Purpose
This file provides the out-of-line implementation pieces for the GNU extension `__gnu_cxx::bitmap_allocator`. It covers free-list allocation/recycling logic and explicit instantiations for the supported character specializations.

## Important APIs/Data Structures
- `__detail::__mini_vector<...>` explicit instantiations support internal compact storage used by the allocator implementation.
- `free_list::_M_get(size_t)` obtains a block either from the sorted free list or from `::operator new`, with retry behavior after clearing cached blocks.
- `free_list::_M_clear()` releases every cached block in the free list.
- Explicit instantiations at the end emit `bitmap_allocator<char>` and `bitmap_allocator<wchar_t>`.

## Control Flow
- `_M_get` optionally locks the free-list mutex, lower-bounds the free-list vector by requested size, and either reuses a cached block or allocates a fresh one.
- On allocation failure it clears the free list and retries once more before throwing `std::bad_alloc`.
- `_M_clear` locks, walks every stored block pointer, deletes them, and empties the vector.

## Dependencies
- Includes `<ext/bitmap_allocator.h>`.
- Uses thread support conditionally via `__GTHREADS`, allocator mutex types, and `__scoped_lock`.
- Depends on the internal `__lower_bound` helper and free-list ordering predicate from the bitmap allocator header.

## Integration Points
- This is the compiled implementation backing the extension allocator declarations in `ext/bitmap_allocator.h`.
- It integrates with the general libstdc++ memory allocation path by ultimately relying on global `::operator new` / `::operator delete`.

## Risks
- Concurrency depends on correct locking around the shared free list and on the assumption that `operator new` itself is thread-safe.
- The “clear and retry” strategy can cause surprising allocator behavior under pressure and may amplify contention in allocation-heavy code.
- The file only instantiates `char` and `wchar_t`, so other uses still depend on templates elsewhere.

## Test/Build Signals
- This source is always listed in the C++98 runtime sources, not just extern-template mode.
- The retry-on-`bad_alloc` path and free-list reuse behavior are the most obvious functional test targets.
