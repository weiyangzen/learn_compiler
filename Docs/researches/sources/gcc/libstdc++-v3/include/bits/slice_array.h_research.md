# Research: sources/gcc/libstdc++-v3/include/bits/slice_array.h

## Purpose
This internal `valarray` header implements `std::slice` and `std::slice_array`. `slice` describes a one-dimensional strided view, while `slice_array` is the proxy object returned by `valarray::operator[](slice)` for assigning to or mutating that referenced subset.

## Important APIs/data structures
- `class slice` stores:
  - `_M_off` start offset,
  - `_M_sz` element count,
  - `_M_st` stride.
- `slice` API is small: default constructor, `(offset, size, stride)` constructor, and accessors `start()`, `size()`, `stride()`.
- `template<class _Tp> class slice_array` stores:
  - `_M_sz`,
  - `_M_stride`,
  - `_M_array`, a proxy/reference wrapper into the underlying valarray storage.
- `slice_array` supports:
  - copy construction and proxy-to-proxy assignment,
  - assignment from scalar, `valarray<_Tp>`, and expression-template `_Expr<_Dom, _Tp>`,
  - compound assignment operators for arithmetic, bitwise, and shift operations against both `valarray` and `_Expr`.

## Control flow
- `slice` is a passive value object; its constructors only record the indexing parameters.
- `slice_array` objects are created only through the private constructor `slice_array(_Array<_Tp>, const slice&)`, which computes the base pointer as `__a.begin() + __s.start()` and stores stride/size metadata.
- Assignment and update operators never allocate. They dispatch into valarray helper routines:
  - `std::__valarray_copy` for proxy-to-proxy, `valarray`, and expression assignment,
  - `std::__valarray_fill` for scalar assignment,
  - `_Array_augmented_*` helpers for compound assignments.
- The macro `_DEFINE_VALARRAY_OPERATOR` generates the repetitive operator overloads so both `valarray` and expression-template inputs share the same underlying augmented-update helpers.

## Dependencies
- This header is internal to `<valarray>` and assumes supporting types/functions already exist, including `valarray`, `_Array`, `_Expr`, `__valarray_copy`, `__valarray_fill`, and `_Array_augmented_*` helpers.
- It uses namespace/version macros from libstdc++ but does not include additional headers directly here because it is meant to be included from the larger `valarray` implementation.

## Integration points
- `valarray::operator[](slice)` is the primary producer of `slice_array`.
- Expression-template overloads tie this proxy into libstdc++’s valarray lazy-evaluation system, allowing slice updates from computed expressions without materializing intermediate arrays.
- Because `slice_array` is a proxy over existing storage, assignments mutate the original `valarray` elements rather than a copied subset.

## Risks
- All semantics depend on the underlying `_Array` view staying valid; `slice_array` is a non-owning proxy and can become dangerous if used outside the lifetime/consistency assumptions of the parent `valarray`.
- There are no local bounds checks in this header; correctness relies on `slice` parameters and upstream `valarray` operations being well-formed.
- Proxy assignment between overlapping slices uses shared helper routines; behavior relies on those helpers handling overlap and traversal order correctly.
- The macro-generated operator set is broad, so regressions in one augmented helper can affect many surface operators at once.

## Test/build signals
- This is a long-standing internal libstdc++ header with minimal conditional compilation beyond C++11 deletion of the default constructor.
- It contains a documented library defect reference (LWG 543) for the default `slice` constructor and another comment around valarray helper usefulness, indicating historical compatibility concerns.
- Good validation targets include slice-to-slice assignment, scalar fill, expression-template updates, different strides, and overlapping slice scenarios in the surrounding `valarray` test suite.
