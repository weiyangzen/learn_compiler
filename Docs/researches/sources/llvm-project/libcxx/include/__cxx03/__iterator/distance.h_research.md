# Research: sources/llvm-project/libcxx/include/__cxx03/__iterator/distance.h

## Purpose
Implements `std::distance` by dispatching on iterator category.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__distance`, `__r`, `distance`, `iterator_category`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Behavior is template-based and inline. Operations dispatch through iterator traits or category tags, adapt an underlying iterator/container/stream pointer, and implement standard iterator operators as forwarding layers.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__iterator/iterator_traits.h>`, `<__cxx03/__type_traits/decay.h>`, `<__cxx03/__type_traits/remove_cvref.h>`.

## Integration Points
Used by `<iterator>`, algorithms, containers, and stream code as the shared iterator abstraction layer.

## Risks
Iterator category, reference, and end-state semantics drive algorithm overload selection. Proxy iterators, stream failures, wrapped pointers, and const/non-const conversions are common regression points.

## Test/Build Signals
Run iterator and algorithm tests covering category dispatch, const conversion, proxy references, stream end states, and mixed iterator comparisons.
