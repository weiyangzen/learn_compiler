# Research: sources/gcc/libstdc++-v3/include/bits/unique_ptr.h

## Purpose
`unique_ptr.h` implements `std::unique_ptr`, `std::default_delete`, supporting helpers such as `make_unique`, comparisons, hashing, stream output, and some variant integration. It is the core libstdc++ ownership type for move-only RAII management of single objects and dynamic arrays.

## Important APIs/data structures
- `default_delete<_Tp>` and `default_delete<_Tp[]>` provide the standard deleters for scalar and array ownership, with conversion constraints that preserve safe delete semantics.
- `__uniq_ptr_impl<_Tp, _Dp>` is the storage engine. It keeps the pointer and deleter in `tuple<pointer, _Dp> _M_t`, infers the `pointer` type from `deleter_type::pointer` when available, and centralizes `reset`, `release`, and `swap`.
- `__uniq_ptr_data<_Tp, _Dp, ...>` conditionally defaults or deletes move operations based on deleter move-constructibility and move-assignability.
- `unique_ptr<_Tp, _Dp>` is the single-object specialization with pointer observers (`get`, `operator*`, `operator->`), modifiers (`release`, `reset`, `swap`), move conversion from compatible `unique_ptr`, and deletion of copy operations.
- `unique_ptr<_Tp[], _Dp>` is the runtime-array specialization with `operator[]`, raw-pointer conversion constraints, and array-safe move conversions.
- Free helpers include `swap`, relational and equality comparisons, C++20 three-way comparisons where available, `hash<unique_ptr<...>>`, `make_unique`, `make_unique_for_overwrite`, and stream insertion.
- Variable template `__is_unique_ptr` and the `__detail::__variant::_Never_valueless_alt<std::unique_ptr<...>>` specialization provide internal type traits/integration.

## Control flow
- Ownership is funneled through `__uniq_ptr_impl`. `reset` swaps in a new pointer and invokes the deleter on the old pointer if non-null; `release` nulls the stored pointer and returns the old one.
- Single-object `unique_ptr` constructors constrain deleter initialization paths:
  - default construction requires a non-pointer default-constructible deleter
  - pointer-taking constructors separate copy-constructed deleter and rvalue deleter cases
  - lvalue-reference deleter misuse is deleted explicitly
- Move conversion constructors and assignments from `unique_ptr<_Up, _Ep>` require safe pointer conversion and compatible deleter conversion/assignment.
- The destructor statically checks that the deleter is invocable with the stored pointer type, then invokes it when the stored pointer is non-null and zeroes the stored pointer afterward.
- `operator*` asserts non-nullness and, when builtin support exists, statically rejects dereference forms that would bind a returned reference to a temporary.
- Array specialization mirrors the same lifecycle rules but exposes indexed access and constrains raw-pointer and converting ownership transfers to array-safe conversions only.
- `make_unique` and `make_unique_for_overwrite` dispatch through `_MakeUniq` helpers to distinguish scalar types, unknown-bound arrays, and forbidden known-bound arrays.

## Dependencies
- Standard/internal headers: `bits/c++config.h`, `debug/assertions.h`, `<type_traits>`, `<tuple>`, `bits/stl_function.h`, `bits/functional_hash.h`, and for newer standards `<compare>` and hosted-only `bits/ostream.h`.
- Uses many libstdc++ internal traits/macros such as `_Require`, `__void_t`, `__enable_if_t`, `__is_invocable`, `__is_swappable`, `_GLIBCXX23_CONSTEXPR`, and `_GLIBCXX_DEBUG_PEDASSERT`.
- Integrates with deprecated `auto_ptr` when that compatibility mode is enabled.
- Some features are conditional on hosted mode, C++14+, C++20+, concepts support, or three-way comparison support.

## Integration points
- This is the implementation backend for the public `<memory>` header.
- Hash support allows `unique_ptr` to be used in unordered containers keyed by ownership objects, hashing by stored pointer value.
- `make_unique` and `make_unique_for_overwrite` are the preferred public construction helpers layered directly in this header.
- The stream insertion operator exposes pointer-value formatting for hosted C++20 builds.
- The `_Never_valueless_alt` specialization tells `variant` that `unique_ptr` alternatives can preserve strong exception safety for emplacement.

## Risks
- Pointer semantics depend on deleter traits. Custom deleters can change the stored pointer type, move properties, swappability, and hashability, so behavior is more complex than raw `T*` ownership.
- The array specialization intentionally rejects some conversions that would be legal for scalar pointers, because `delete[]` through a base pointer is undefined. This area is safety-critical and easy to regress.
- Destruction and `reset` are exception-sensitive only insofar as deleters are expected not to throw; throwing deleters would interact badly with stack unwinding and standard library assumptions.
- `release()` transfers ownership without deletion, which is necessary but a common source of leaks if callers do not immediately rehome or delete the raw pointer.
- The large amount of feature gating and defect-resolution logic means behavior varies materially across language modes and hosted/freestanding builds.

## Test/build signals
- The file contains numerous `static_assert`s enforcing incomplete-type deletion rules, deleter invocability, swappability, and non-dangling dereference behavior.
- Several comments tie code to library defect reports, including DR 740, LWG 2762, 2766, 2948, 4148, and 4324, which clarifies intended edge-case behavior.
- Build-time feature macros gate modern APIs like `make_unique_for_overwrite`, stream insertion, and spaceship comparisons, so language-mode coverage is important.
- No self-contained tests are present here; validation relies on `<memory>`, allocator, hashing, and variant conformance coverage in the broader libstdc++ testsuite.
