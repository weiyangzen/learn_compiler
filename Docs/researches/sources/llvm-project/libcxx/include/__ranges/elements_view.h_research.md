# Research: sources/llvm-project/libcxx/include/__ranges/elements_view.h

## Purpose
Implements `views::elements<N>`, `views::keys`, and `views::values`, projecting tuple-like elements of an input range.

## Important APIs/Data Structures
`elements_view<_View, _Np>` stores `_View __base_` and defines nested iterator and sentinel types. It checks tuple-like support with `__has_tuple_element` and returnability with `__returnable_element`. Aliases `keys_view` and `values_view` select indices zero and one.

## Control Flow
`begin` wraps the base iterator. `end` returns an iterator for common ranges or a sentinel otherwise. Iterator dereference calls `std::get<_Np>(*current)` for reference-producing ranges, or converts the selected element to a value when the range reference is not itself a reference. Iterator category follows the base but downgrades to input when dereference does not produce an lvalue reference.

## Dependencies
Uses tuple traits, `std::get`, iterator concepts, range concepts and access, `views::all`, size, borrowed-range customization, and range adaptor support.

## Integration Points
Exposed through `views::elements<N>`, `views::keys`, and `views::values`. Borrowed status propagates from the base view, and size forwards when available.

## Risks
Proxy tuple-like references are subtle: value conversion in `__get_element` must match standard return rules. Iterator category downgrades are necessary to avoid overpromising multi-pass/reference semantics. ADL and tuple-like conformance depend on included tuple support.

## Test/Build Signals
Tests should cover pairs, tuples, proxy tuple-like ranges, keys/values aliases, const and non-const iteration, common and non-common ranges, category propagation, borrowed propagation, size forwarding, and invalid index rejection.
