# Research: sources/gcc/libstdc++-v3/include/ext/debug_allocator.h

## Purpose
This header defines `__gnu_cxx::debug_allocator`, a meta-allocator that wraps another allocator and stores the requested allocation count in a hidden prefix so deallocation can verify the caller passes the correct size.

## Important APIs/Data Structures
- `debug_allocator<_Alloc>`: public wrapper allocator.
- `_Traits = __alloc_traits<_Alloc>`: allocator-traits adapter used for forwarding.
- `_M_extra`: number of `value_type` slots consumed by the hidden size header.
- `_M_allocator`: the underlying allocator instance.
- `rebind<_Up>::other`: standard allocator rebinding support.

## Control Flow
- Construction computes `_M_extra` from the size of `size_type` relative to `value_type`.
- `allocate(n)` and `allocate(n, hint)` ask the underlying allocator for `n + _M_extra` objects, write `n` into the hidden prefix, and return a pointer advanced past the metadata.
- `deallocate(p, n)` checks for null, rewinds to the real pointer, validates that the stored size matches `n`, and throws `runtime_error` if the size is wrong or the pointer is null.
- `construct`, `destroy`, and `max_size` simply forward through allocator traits after accounting for the hidden prefix space.

## Dependencies
- `<ext/alloc_traits.h>` for allocator forwarding.
- `<stdexcept>` and `<bits/stdexcept_throw.h>` for runtime error reporting.

## Integration Points
- Can wrap arbitrary allocators to catch common container or user mistakes in deallocation size accounting.
- Integrates cleanly with standard allocator-aware containers because it preserves the normal allocator surface, including `rebind`.

## Risks
- The allocator only validates size consistency, not full heap integrity.
- It assumes pointer arithmetic and prefix reinterpretation are valid for the underlying allocator's pointer model; this is safest with ordinary contiguous pointer allocators.
- Deallocating null is treated as an error here, which is stricter than some allocator expectations and can expose latent caller assumptions.

## Test/Build Signals
- Strong runtime signal: deliberate wrong-size deallocation should throw `"debug_allocator::deallocate wrong size"`.
- Another useful signal is null-pointer deallocation throwing the dedicated runtime error.
- Fancy-pointer compatibility depends on `__alloc_traits` support and the underlying allocator model.
