# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_fixed_size.h

## Purpose
This header implements the `simd_abi::fixed_size<_Np>` storage model. Instead of assuming one native register width, it represents a fixed-size SIMD object as a recursively-defined tuple of native ABI chunks plus scalar tails when needed, while preserving the documented fixed-size layout and pass-by-value guarantees.

## Important APIs/Data Structures
- The opening comment defines the fixed-size ABI contract: stack passing, `array<_Tp, _Np>`-compatible layout for `simd`, bitset-like layout for `simd_mask`, and alignment derived from total byte size.
- `_SimdTuple<_Tp, ...>` is the core storage structure. It recursively stores `first` plus `second`, tracks tuple metadata (`_S_tuple_size`, `_S_size`, `_S_first_size`, `_S_is_homogeneous`), and exposes helper methods such as `_M_at`, `_M_simd_at`, `_S_generate`, `_M_apply_wrapped`, `_M_extract_argument`, `_M_skip_argument`, `_M_assign_front`, and `_M_apply_per_chunk`.
- Tuple utility helpers include `__simd_tuple_element`, `__simd_tuple_concat`, `__simd_tuple_pop_front`, `__get_simd_at`, `__get_tuple_at`, `__make_meta`, and `_WithOffset`/`__add_offset` offset wrappers.
- `__tuple_element_meta` packages per-chunk ABI metadata, offset information, mask extraction helpers, and shifted mask reassembly helpers so chunk-wise algorithms can stay generic.
- `__fixed_size_storage_t`, `__to_simd_tuple`, and `__make_simd_tuple` build the actual chunk decomposition type for a requested lane count and help reconstruct tuples from converted chunk arrays.
- `_CommonImplFixedSize`, `_SimdImplFixedSize<_Np>`, and `_MaskImplFixedSize<_Np>` are the ABI implementation classes that expose load/store, masked memory, reductions, arithmetic/logical composition, mask operations, and comparisons to the public `simd`/`simd_mask` layer.

## Control Flow
- At the storage level, control flow is recursive. `_SimdTuple` methods repeatedly consume or rebuild the `first` chunk and recurse into `second` until the tuple tail is empty.
- `_S_generate` creates tuple storage chunk by chunk by calling a generator with `__tuple_element_meta` descriptors that know each chunk's offset and ABI.
- `_M_apply_per_chunk` is the central chunk-wise execution engine. It calls an operation on the front chunk, optionally writes modified chunk arguments back into lvalue inputs, and recurses through the remainder tuple.
- `_M_extract_argument` and `_M_skip_argument` implement width-aware chunk slicing when a function operating on one tuple needs to consume matching-width pieces from another tuple or from an offset-adjusted wrapper.
- `_SimdImplFixedSize` lifts those tuple primitives into ABI operations. Broadcast, generation, load, store, masked load/store, min/max, complement, arithmetic, and comparisons are executed by iterating over chunks and delegating to the chunk ABI's own implementation.
- Reduction is the most involved runtime algorithm: it prefers direct reduction for one chunk, has small special cases for tuple-plus-scalar/tuple-plus-two-lane tails, and otherwise reduces by pairing chunks, widening smaller chunks into larger temporaries when needed, constructing an intermediate smaller fixed-size SIMD value, and recursing until one scalar result remains.
- `_MaskImplFixedSize` stores masks in one sanitized bitmask value. It loads/stores either directly or chunk-wise, iterates selected bits for masked memory operations, and implements logical/bitwise predicates entirely in bitmask form.

## Dependencies
- Includes `<array>` and depends on the namespace/configuration macros from `simd_detail.h`.
- Relies on the surrounding SIMD implementation for `simd`, `simd_mask`, ABI tags, `_SimdTraits`, `_BitMask`/`_SanitizedBitMask`, `where`, `reduce`, `fixed_size_simd`, `__call_with_n_evaluations`, `__for_each`, and mask helpers supplied by native ABI implementations.
- Works closely with `simd_converter.h`, which consumes `_SimdTuple` metadata and helper functions to move values between fixed-size and native-register representations.

## Integration Points
- This header is the canonical storage backend for any public `simd<_Tp, simd_abi::fixed_size<_Np>>` and matching `simd_mask`.
- It composes native ABI implementations rather than replacing them: each tuple chunk delegates actual vector operations to the chunk ABI's `_SimdImpl` and `_MaskImpl`.
- Conversion and casting code uses `__fixed_size_storage_t`, `__to_simd_tuple`, tuple slicing helpers, and mask metadata from this header to bridge between fixed-size objects and native-register SIMD members.

## Risks
- The tuple/offset machinery is subtle. A small mistake in `_S_offset`, `_M_skip_argument`, or memcpy-based front assignment can corrupt lane ordering while preserving sizes and types.
- Masked load/store deliberately suppresses array-bounds diagnostics and pushes responsibility for valid masked pointer arithmetic to callers. That is necessary for the abstraction, but it makes misuse harder to catch locally.
- Reduction logic has many shape-dependent branches for uneven chunk sizes and scalar tails. It is a likely regression point when changing chunk selection rules or adding new ABI combinations.
- The fixed-size ABI promises layout compatibility with arrays/bitsets. Any change to tuple composition or alignment rules has ABI consequences beyond this header.

## Test/Build Signals
- The header is enabled only for C++17 and later.
- Multiple compile-time guards enforce key assumptions, including non-fixed-size chunk ABIs inside `_SimdTuple` and the requirement that one `_ULLong` can hold all mask bits for `_MaskImplFixedSize`.
- Layout-sensitive operations use `__builtin_memcpy` intentionally, so successful compilation across targets is an important signal that the storage model still matches compiler vector-layout expectations.
- There is no embedded test harness. Effective verification comes from downstream fixed-size SIMD tests that exercise storage layout, conversions, reductions, masked memory operations, and public `where`/`reduce` behavior on tuples with mixed native chunk widths.
