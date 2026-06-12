# Research: sources/gcc/libstdc++-v3/include/bits/simd_iterator.h

## Purpose
`simd_iterator.h` defines the internal iterator type used to traverse `basic_vec` and `basic_mask` lane values. It gives SIMD objects standard iterator semantics without exposing their storage representation directly.

## Important APIs/data structures
- `template<typename _Vp> class __iterator` is the sole type in this header.
- It stores:
  `_Vp* _M_data` pointing at the owning SIMD object,
  `__simd_size_type _M_offset` representing the current lane index.
- It declares friendship with `__iterator<const _Vp>`, `_VecBase`, and `_MaskBase`, which are expected to construct iterators over vector and mask objects.
- Iterator traits:
  `value_type = typename _Vp::value_type`,
  `iterator_category = input_iterator_tag`,
  `iterator_concept = random_access_iterator_tag`,
  `difference_type = __simd_size_type`.

## Control flow
- Construction is usually internal: `_VecBase` or `_MaskBase` passes the owning object and starting lane offset to the private constructor.
- Dereference and indexing forward to `(*_M_data)[index]`, meaning actual bounds checking and lane extraction are delegated to the vector/mask `operator[]`.
- Increment, decrement, arithmetic assignment, `+`, `-`, and difference operators manipulate `_M_offset` directly.
- Sentinel comparisons use `std::default_sentinel_t` and treat `_Vp::size.value` as the logical end position.
- Conversion from mutable iterator to const iterator is supported via the constrained copy constructor.

## Dependencies
- Includes `simd_details.h` for `__simd_size_type` and SIMD forward declarations.
- Enabled only in C++26 mode.
- Depends on `_Vp` exposing `value_type`, `size.value`, and `operator[]`.

## Integration points
- This iterator is an internal building block for making `basic_vec` and `basic_mask` range-friendly.
- It relies on vector/mask base classes to create begin/end iterators and on lane access operators to supply element values.
- Sentinel-based iteration means it integrates naturally with ranges algorithms once exposed by the owning types.

## Risks
- The iterator returns lane values by value, not by reference, so mutation-through-iterator is intentionally absent.
- `iterator_category` is only `input_iterator_tag` while `iterator_concept` is `random_access_iterator_tag`; algorithms that use legacy category tags versus modern iterator concepts may see different capabilities.
- Correctness assumes `_Vp::size.value` and `operator[]` enforce consistent bounds semantics.

## Test/build signals
- Relevant tests are compile-time iterator concept checks plus runtime traversal over vectors and masks.
- Arithmetic, sentinel comparisons, and const-iterator conversion should all be covered because the class is small and entirely inline.
- Since the iterator delegates element access, failures here often indicate mismatches in vector/mask indexing rather than bugs local to this header.
