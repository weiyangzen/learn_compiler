# Research: sources/gcc/libstdc++-v3/include/bits/stl_pair.h

## Purpose

This header is libstdc++'s internal implementation of `std::pair`. It provides the core two-field aggregate, its constructor and assignment matrix across language modes, comparison and swap support, `make_pair`, and the tuple-like interface that lets `pair` participate in structured bindings, `std::get`, and newer tuple-like/ranges integrations.

## Important APIs and data structures

- `std::piecewise_construct_t` and the inline `piecewise_construct` constant provide the tag used for piecewise construction.
- `template<typename _T1, typename _T2> struct pair` is the central data structure, with public members `first` and `second`.
- The implementation uses `__pair_base<_T1, _T2>` to control assignment defaults and ABI details.
- Constructor support is broad:
  - default, copy, move, forwarding, converting pair-to-pair, and piecewise constructors,
  - C++23 tuple-like/pair-like constructors behind `__glibcxx_tuple_like`,
  - C++23 const-qualified swap/assignment support for range zip style uses behind `__glibcxx_ranges_zip`.
- Assignment support mirrors constructor support, with constrained overloads in concept-enabled builds and `enable_if`-based overloads in older modes.
- Relational helpers:
  - `operator==`,
  - `operator<=>` in three-way-comparison builds,
  - legacy relational operators in older modes.
- Utility APIs:
  - `swap(pair&, pair&)`,
  - `make_pair`.
- Tuple integration:
  - `tuple_size<pair<...>>`,
  - `tuple_element<0/1, pair<...>>`,
  - indexed `get`,
  - type-based `get` when `__glibcxx_tuples_by_type` is available.
- C++23 common-reference/common-type specializations for `pair` are added when ranges zip support is enabled.

## Control flow

The file is organized around language-version splits.

- Early sections declare tuple-like forward declarations and concepts/helpers used by newer constructors.
- The `pair` definition then selects one of three implementation strategies:
  - C++20 concepts path using `requires`, `explicit(bool)`, and constexpr-heavy constraints.
  - C++11/14/17 path using `_PCC` and `enable_if` helpers for constructibility, convertibility, and move/copy assignment gating.
  - C++03 fallback with simpler constructors and legacy operators.
- Constructor and assignment overloads guard against invalid or dangerous instantiations:
  - concept mode uses `_S_constructible`, `_S_convertible`, `_S_assignable`, and `_S_dangles`,
  - pre-concepts mode uses `_PCC` predicates and optional debug-mode dangling-reference checks.
- Non-member comparison and swap functions dispatch directly to member state or `pair::swap`.
- `make_pair` decays and strips wrapper types before forwarding into a `pair`.
- The tail of the file exposes tuple protocol specializations and `get` overloads, making `pair` integrate with tuple-oriented generic code.

## Dependencies

- `<type_traits>` for trait-driven enablement and constraint checks.
- `<bits/move.h>` for `std::move`, `std::forward`, and `swap`.
- `<bits/utility.h>` for tuple traits and helper aliases.
- `<compare>` in C++20 for spaceship support.
- Internal feature macros strongly affect the compiled surface:
  - `__glibcxx_tuple_like`,
  - `__glibcxx_ranges_zip`,
  - `__glibcxx_tuples_by_type`,
  - `_GLIBCXX_DEBUG`,
  - `_GLIBCXX_USE_DEPRECATED`.

## Integration points

- `stl_tempbuf.h` depends on `pair` for the return type of `get_temporary_buffer`.
- Associative container internals and many algorithms use `pair<iterator, bool>` and similar status returns.
- The tuple-like interface makes `pair` usable by structured bindings, tuple algorithms, and pair-like constructors in other library components.
- The common-type/common-reference specializations are a bridge into C++23 ranges zip/view machinery.

## Risks

- The overload matrix is dense and highly feature-gated; small changes can easily create ambiguity or silently change overload resolution.
- Dangling-reference prevention differs by language mode and debug support; behavior is more explicit in concepts builds than in older modes.
- Tuple-like and pair-like constructors broaden interoperability but also enlarge the surface for accidental conversions.
- ABI sensitivity is implicit here: `pair` is foundational, widely instantiated, and used in public container APIs.

## Test/build signals

- Multiple `_GLIBCXX_RESOLVE_LIB_DEFECTS` comments show this file carries standard-defect compatibility behavior, including pair ordering and `make_pair`.
- Debug-only dangling reference diagnostics are enabled when the compiler exposes `__reference_constructs_from_temporary` and `_GLIBCXX_DEBUG` is set.
- The file uses explicit feature gates for C++23/C++26 evolution, so build coverage needs multiple language modes.
- Presence of deduction guides, spaceship operators, tuple protocol specializations, and common-reference hooks indicates this header is a major conformance surface for utility/ranges tests.
