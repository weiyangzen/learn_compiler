# Research: sources/gcc/libstdc++-v3/include/bits/stl_tempbuf.h

## Purpose

This header implements legacy temporary-buffer utilities and the internal `_Temporary_buffer` RAII helper. It provides a way to allocate raw temporary storage, optionally construct objects into it, and release the storage with allocator- and alignment-aware cleanup logic.

## Important APIs and data structures

- `namespace std::__detail`
  - `__get_temporary_buffer<_Tp>(ptrdiff_t)` allocates storage for exactly `__len` elements or returns null,
  - `__return_temporary_buffer(_Tp*, size_t)` deallocates storage, accounting for sized and aligned delete support.
- Deprecated public functions:
  - `get_temporary_buffer<_Tp>(ptrdiff_t)` returns `pair<_Tp*, ptrdiff_t>`,
  - `return_temporary_buffer(_Tp*)`.
- `template<typename _ForwardIterator, typename _Tp> class _Temporary_buffer`
  - stores requested length, actual length, and raw pointer in `_Impl`,
  - offers `size`, `_M_requested_size`, `begin`, and `end`,
  - constructor allocates storage and value-initializes it from a seed iterator path,
  - destructor destroys constructed objects and frees storage.
- `__uninitialized_construct_buf_dispatch` and `__uninitialized_construct_buf` implement the construction algorithm used by `_Temporary_buffer`.

## Control flow

- `get_temporary_buffer` clamps the requested length to a maximum representable count, then repeatedly tries to allocate:
  - attempt exact allocation,
  - if allocation fails, halve the request (rounded up),
  - stop at zero and return an empty pair.
- `_Temporary_buffer::_Impl` uses the deprecated public allocator helper to obtain storage and records actual length.
- `_Temporary_buffer` then calls `__uninitialized_construct_buf(begin(), end(), __seed)`.
- Non-trivial construction path:
  - construct the first element from `*__seed`,
  - construct each subsequent element by moving from the previous constructed element,
  - write the final moved value back into `*__seed`,
  - destroy partially constructed objects and rethrow if any construction fails.
- Destruction runs in two layers:
  - `_Temporary_buffer::~_Temporary_buffer` destroys contained objects,
  - `_Impl::~_Impl` returns raw storage via `__return_temporary_buffer`.

## Dependencies

- `<new>` for allocation primitives and alignment forms.
- `<bits/exception_defines.h>` for `__try`/`__catch` exception macros.
- `<bits/stl_construct.h>` for `_Construct` and `_Destroy`.
- `<bits/stl_pair.h>` for the deprecated public return type.
- `<ext/numeric_traits.h>` for maximum `ptrdiff_t` calculations.
- Build behavior depends on:
  - `__cpp_aligned_new`,
  - `__cpp_sized_deallocation`,
  - compiler builtins for operator new/delete.

## Integration points

- The header comment says `_Temporary_buffer` is used by `stl_algo.h` and `ext/memory`, where it underpins higher-level temporary buffer abstractions.
- `pair` integration is explicit in the public deprecated API.
- Construction helpers integrate with iterator/value semantics, not allocators or containers directly.

## Risks

- The public API is deprecated, so this file mixes compatibility support with still-used internals.
- The construction algorithm intentionally moves through the buffer and temporarily mutates the seed value; that is subtle and could surprise maintainers.
- Exception safety depends on correctly destroying partially constructed ranges before rethrow.
- Alignment and sized-deallocation branches make memory-management correctness sensitive to feature macros and compiler support.

## Test/build signals

- Both public functions are `_GLIBCXX17_DEPRECATED`, so warnings are expected in modern builds.
- The file contains explicit nothrow allocation behavior, overflow checks, and alignment branches, which are natural test targets.
- The presence of partial-construction rollback logic indicates the need for throwing-constructor tests.
- Build coverage should exercise trivial and non-trivial element types, aligned types, and zero/failed allocation paths.
