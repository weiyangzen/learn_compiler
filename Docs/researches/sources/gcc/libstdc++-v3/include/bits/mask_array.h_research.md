# Research: sources/gcc/libstdc++-v3/include/bits/mask_array.h

## Purpose
`bits/mask_array.h` implements `std::mask_array`, the proxy type returned by `valarray` masking operations. It provides write access to a subset of an underlying `valarray` selected by a boolean mask.

## Important APIs/Data Structures
- `template<class _Tp> class mask_array`.
- Private storage members `_M_sz`, `_M_mask`, and `_M_array`, which capture the selected view over the original array.
- Assignment and compound-assignment operators from another `mask_array`, `valarray<_Tp>`, scalar `_Tp`, and expression-template wrappers `_Expr<_Dom, _Tp>`.
- Macro-generated operator bodies that map arithmetic and bitwise updates to `_Array_augmented_*` helpers.

## Control Flow
- Construction is restricted: only `valarray<_Tp>` can create a `mask_array` via the private constructor, enforced by friendship.
- Copy assignment validates matching sizes with `__glibcxx_assert` and then copies selected elements with `std::__valarray_copy`.
- Scalar assignment uses `std::__valarray_fill` to write every masked slot.
- `valarray` and expression assignments validate size and then forward to `std::__valarray_copy`.
- Compound operators route through `_Array_augmented_*` helper functions, applying the operator only to masked elements.

## Dependencies
- Depends on `valarray` internals such as `_Array`, `_Expr`, `std::__valarray_copy`, `std::__valarray_fill`, and `_Array_augmented_*`.
- Relies on `__glibcxx_assert` for debug-time size checking.
- Lives inside the `numeric_arrays` subsystem and assumes the surrounding `valarray` machinery has already been declared.

## Integration Points
- Produced by `valarray<bool>` indexing on `valarray<_Tp>`.
- Works with libstdc++'s expression-template domain types so masked updates can consume delayed `valarray` expressions directly.
- Its friend relationship with `valarray<_Tp>` is the core integration hook; user code is not expected to instantiate it directly.

## Risks
- This type is a non-owning proxy; storing it past the lifetime of the source `valarray` would be unsafe.
- Semantics depend heavily on internal helper correctness, so changes in `valarray` expression internals can silently affect masked writes.
- Size mismatches are only asserted, not recovered from; release builds depend on callers respecting the contract.

## Test/Build Signals
- Good signals are masked assignment, scalar fill, and compound-operation tests that verify only selected indices change.
- Expression-template coverage matters because many overloads accept `_Expr<_Dom, _Tp>` rather than materialized `valarray`s.
- Because this is header-only inline code, most regressions appear as template instantiation or semantic failures in `<valarray>` tests.
