# Research: sources/llvm-project/libcxx/include/__cxx03/__iterator/reverse_iterator.h

## Purpose
Implements `std::reverse_iterator`, the standard adaptor that reverses traversal direction for bidirectional/random-access iterators.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_TEMPLATE_VIS`, `_Iter`, `iterator_category`, `pointer`, `value_type`, `difference_type`, `reference`, `current`, `base`, `addressof`, `__tmp`, `reverse_iterator`, `__unwrap_iter_impl`, `_UnwrappedIter`, `__unwrap`, `_ReverseWrapper`, `__rewrap`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Behavior is template-based and inline. Operations dispatch through iterator traits or category tags, adapt an underlying iterator/container/stream pointer, and implement standard iterator operators as forwarding layers.

## Dependencies
Direct includes: `<__cxx03/__algorithm/unwrap_iter.h>`, `<__cxx03/__config>`, `<__cxx03/__iterator/advance.h>`, `<__cxx03/__iterator/iterator.h>`, `<__cxx03/__iterator/iterator_traits.h>`, `<__cxx03/__iterator/next.h>`, `<__cxx03/__iterator/prev.h>`, `<__cxx03/__iterator/segmented_iterator.h>`, `<__cxx03/__memory/addressof.h>`, `<__cxx03/__type_traits/conditional.h>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/is_assignable.h>`, `<__cxx03/__type_traits/is_convertible.h>`, `<__cxx03/__type_traits/is_nothrow_constructible.h>`, `<__cxx03/__type_traits/is_pointer.h>`, `<__cxx03/__type_traits/is_same.h>`.

## Integration Points
Used by `<iterator>`, algorithms, containers, and stream code as the shared iterator abstraction layer.

## Risks
Iterator category, reference, and end-state semantics drive algorithm overload selection. Proxy iterators, stream failures, wrapped pointers, and const/non-const conversions are common regression points.

## Test/Build Signals
Run iterator and algorithm tests covering category dispatch, const conversion, proxy references, stream end states, and mixed iterator comparisons.
