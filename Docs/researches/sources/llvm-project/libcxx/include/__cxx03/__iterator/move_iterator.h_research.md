# Research: sources/llvm-project/libcxx/include/__cxx03/__iterator/move_iterator.h

## Purpose
Implements `std::move_iterator`, adapting an underlying iterator so dereference yields an rvalue reference for move-aware algorithms.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_TEMPLATE_VIS`, `iterator_type`, `value_type`, `difference_type`, `pointer`, `__reference`, `move`, `__current_`, `base`, `__tmp`, `move_iterator`, `make_move_iterator`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Behavior is template-based and inline. Operations dispatch through iterator traits or category tags, adapt an underlying iterator/container/stream pointer, and implement standard iterator operators as forwarding layers.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__iterator/iterator_traits.h>`, `<__cxx03/__type_traits/conditional.h>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/is_assignable.h>`, `<__cxx03/__type_traits/is_constructible.h>`, `<__cxx03/__type_traits/is_convertible.h>`, `<__cxx03/__type_traits/is_reference.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__type_traits/remove_reference.h>`, `<__cxx03/__utility/declval.h>`, `<__cxx03/__utility/move.h>`, `<__cxx03/__undef_macros>`.

## Integration Points
Used by `<iterator>`, algorithms, containers, and stream code as the shared iterator abstraction layer.

## Risks
Iterator category, reference, and end-state semantics drive algorithm overload selection. Proxy iterators, stream failures, wrapped pointers, and const/non-const conversions are common regression points.

## Test/Build Signals
Run iterator and algorithm tests covering category dispatch, const conversion, proxy references, stream end states, and mixed iterator comparisons.
