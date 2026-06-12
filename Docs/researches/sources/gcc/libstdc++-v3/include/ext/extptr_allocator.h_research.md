# Research: sources/gcc/libstdc++-v3/include/ext/extptr_allocator.h

## Purpose
This header implements `_ExtPtr_allocator`, an example allocator that allocates with `std::allocator` but exposes non-standard relative-pointer types to exercise container support for fancy pointers.

## Important APIs/Data Structures
- `_ExtPtr_allocator<_Tp>`: primary allocator template.
- Fancy pointer typedefs:
  - `pointer = _Pointer_adapter<_Relative_pointer_impl<_Tp>>`
  - `const_pointer = _Pointer_adapter<_Relative_pointer_impl<const _Tp>>`
- `_M_real_alloc`: underlying `std::allocator<_Tp>`.
- `rebind<_Up>::other`: allocator rebinding.
- Specialization `_ExtPtr_allocator<void>` for legacy allocator completeness.

## Control Flow
- `allocate(n)` delegates to the underlying `std::allocator`, then wraps the returned raw pointer as a fancy pointer.
- `deallocate(pointer p, n)` unwraps with `p.get()` and forwards to `std::allocator`.
- `construct` and `destroy` are overloaded for both raw and fancy pointers; the fancy-pointer overloads forward to the raw-pointer versions via `get()`.
- Equality and `swap` compare or exchange the wrapped underlying allocator.

## Dependencies
- `<memory>`.
- `<ext/numeric_traits.h>` for `max_size`.
- `<ext/pointer.h>` for the relative pointer implementation and adapter types.

## Integration Points
- Designed primarily as a test/example allocator for container support of non-standard pointers.
- Works with the pointer-cast and allocator-traits infrastructure in other GNU extension headers.

## Risks
- Because actual storage still comes from ordinary `std::allocator`, this is not a real shared-memory or offset-based allocator; it only tests pointer-type plumbing.
- Correct operation assumes `_Pointer_adapter` and `_Relative_pointer_impl` satisfy all container pointer requirements.
- The `void` specialization keeps older allocator conventions alive, which matters mostly for compatibility rather than modern design.

## Test/Build Signals
- The main signal is whether standard/GNU containers compile and run correctly with fancy-pointer allocators.
- `max_size()` depends on `__numeric_traits<size_type>::__max`, so integer-traits coverage is relevant.
- Hosted-only extension; unavailable in omitted extension builds.
