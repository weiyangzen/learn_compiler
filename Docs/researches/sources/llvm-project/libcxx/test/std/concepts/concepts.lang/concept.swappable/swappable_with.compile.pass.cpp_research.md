# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.lang/concept.swappable/swappable_with.compile.pass.cpp

## Purpose
This compile-only test validates `std::swappable_with<T, U>`, including symmetry, common-reference requirements, lvalue/rvalue category behavior, ADL swaps, arrays, standard types, and regression coverage for LWG3175 proxy swapping.

## Important APIs/Data Structures
The main API is `std::swappable_with`, with `std::swappable`, `std::common_reference_with`, and `std::ranges::swap` used in supporting checks. Helper templates `check_swappable_with_impl`, `check_swappable_with`, and `check_swappable_with_including_lvalue_ref_to_volatile` expand cv/ref combinations. The file defines many ADL probe structs for one-way swaps, missing common references, const/volatile/rvalue swap support, and union swaps.

## Control Flow
All concept checks are compile-time. Namespaces group fundamental types, ADL probes, standard library types, type-classification negatives, and the LWG3175 proxy regression. The regression uses `constexpr` functions and `assert` inside a `static_assert`.

## Dependencies
It includes `<concepts>`, `<array>`, `<cassert>`, common containers, `<memory>`, `<optional>`, sets, unordered containers, vectors, and libc++ type-classification helpers.

## Integration Points
This file exercises the ranges swap customization point, concept composition, ADL, common-reference computation, and standard container swap compatibility.

## Risks
`swappable_with` is stricter than merely finding two `swap` calls. Missing common references, one-way swap overloads, or non-swappable self-types must reject. Rvalue and cv-qualified cases are easy to accidentally accept.

## Test/Build Signals
Passing is successful C++20-or-later compilation. The LWG3175 constexpr assertions also confirm proxy swap values during constant evaluation.
