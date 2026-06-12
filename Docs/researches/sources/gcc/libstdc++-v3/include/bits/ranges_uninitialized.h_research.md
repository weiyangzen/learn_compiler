# Research: sources/gcc/libstdc++-v3/include/bits/ranges_uninitialized.h

## Purpose

`ranges_uninitialized.h` implements the range-based raw-memory algorithms used to create, copy, move, fill, and destroy objects in uninitialized storage. It is the `<memory>` counterpart to the regular ranges algorithm layer and focuses on object lifetime management, exception safety, and trivial-type fast paths.

## Important APIs and Data Structures

- Internal support in `ranges::__detail`:
  - `__voidify` converts references to `void*` placement-new targets safely.
  - Concepts `__nothrow_input_iterator`, `__nothrow_input_range`, `__nothrow_forward_iterator`, and related sentinel/range concepts constrain acceptable raw-memory iterators.
  - `_DestroyGuard` is an RAII rollback helper that destroys the partially constructed output range if an exception interrupts construction.
- Public CPOs:
  - `ranges::destroy`
  - `ranges::uninitialized_default_construct`
  - `ranges::uninitialized_default_construct_n`
  - `ranges::uninitialized_value_construct`
  - `ranges::uninitialized_value_construct_n`
  - `ranges::uninitialized_copy`
  - `ranges::uninitialized_copy_n`
  - `ranges::uninitialized_move`
  - `ranges::uninitialized_move_n`
  - `ranges::uninitialized_fill`
  - `ranges::uninitialized_fill_n`
  - `ranges::construct_at`
  - `ranges::destroy_at`
  - `ranges::destroy_n`
- Result types reuse `in_out_result` aliases from `ranges_algobase.h`, such as `uninitialized_copy_result` and `uninitialized_move_result`.

## Control Flow

The header consistently splits work between trivial fast paths and guarded element-by-element construction:

- `destroy` / `destroy_n`
  - For trivially destructible value types outside constant evaluation, destruction becomes a cheap iterator advance.
  - Otherwise the algorithms walk the range and call `destroy_at` per element.
- `uninitialized_default_construct*`
  - Trivially default-constructible types skip explicit construction and just advance.
  - Otherwise placement `new` constructs each element, protected by `_DestroyGuard`.
- `uninitialized_value_construct*`
  - For trivial default-constructible and trivially copy-assignable types, they delegate to `ranges::fill` or `fill_n` with a value-initialized temporary.
  - Otherwise they placement-construct `T()` in a guarded loop.
- `uninitialized_copy*` and `uninitialized_move*`
  - If source/output are sized and the output type is trivially constructible/default-constructible/assignable from the source reference category, they delegate to `ranges::copy_n`.
  - Otherwise they placement-construct each output element, using either `*input` or `ranges::iter_move(input)`, under `_DestroyGuard`.
- `uninitialized_fill*`
  - Delegate to `ranges::fill`/`fill_n` when trivial construction plus assignment is sufficient.
  - Otherwise construct each element with placement `new`.
- `destroy_at`
  - Destroys array elements recursively via `ranges::destroy` for array types; otherwise invokes the destructor directly.

The guard object is the central safety mechanism: it remembers the start iterator and current progress, and unless `release()` is called it destroys the partially initialized prefix during stack unwinding.

## Dependencies

- Includes `bits/ranges_algobase.h`, so it depends transitively on the full range concept/access layer and low-level copy/fill result types.
- Requires C++20 concepts mode and uses C++26-related macros such as `_GLIBCXX26_CONSTEXPR` and defaulted value-type parameters.
- Depends on placement `new`, `std::construct_at`, `ranges::iter_move`, and traits such as `is_trivially_constructible_v`, `is_trivially_destructible_v`, and `constructible_from`.

## Integration Points

- This is an internal implementation header for `<memory>`.
- It reuses `ranges::copy_n`, `ranges::fill`, `ranges::fill_n`, `ranges::next`, and result wrappers from `ranges_algobase.h`.
- Containers and allocators that perform uninitialized storage management ultimately rely on these algorithms for range-based bulk construction and destruction.
- `construct_at` and `destroy_at` align the ranges layer with the standardized object-lifetime primitives used elsewhere in the library.

## Risks

- Raw-memory algorithms are correctness-critical: mistakes in trivial-type detection, rollback boundaries, or iterator/reference assumptions can cause leaks, double-destruction, or use of uninitialized storage.
- The custom `__nothrow_*` iterator concepts require lvalue references whose cvref-normalized type matches `iter_value_t`; that narrows applicability and protects assumptions, but also makes these algorithms sensitive to unusual proxy iterators.
- The optimized delegation paths rely on both trivial construction and trivial assignment traits. If those predicates are too permissive, object lifetime rules could be violated.

## Test and Build Signals

- The file is marked as an internal header for `<memory>`, not a public include target.
- It is heavily constexpr-oriented and branches on `is_constant_evaluated()`, so tests need to cover both constant-evaluated and runtime object-lifetime behavior.
- Exception safety is an explicit design goal, evidenced by `_DestroyGuard`; that implies tests should exercise throwing constructors during copy/move/fill/default-construction sequences.
- Because many fast paths forward into `ranges_algobase.h`, regression coverage needs to validate both semantic correctness and the trivial-type optimization boundaries.

