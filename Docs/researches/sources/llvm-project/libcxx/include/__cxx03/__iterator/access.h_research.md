# Research: sources/llvm-project/libcxx/include/__cxx03/__iterator/access.h

## Purpose
Provides `begin`, `end`, `cbegin`, `cend`, `rbegin`, `rend`, and reverse access helpers for arrays and containers.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_Tp`, `begin`, `end`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Behavior is template-based and inline. Operations dispatch through iterator traits or category tags, adapt an underlying iterator/container/stream pointer, and implement standard iterator operators as forwarding layers.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/cstddef>`.

## Integration Points
Used by `<iterator>`, algorithms, containers, and stream code as the shared iterator abstraction layer.

## Risks
Iterator category, reference, and end-state semantics drive algorithm overload selection. Proxy iterators, stream failures, wrapped pointers, and const/non-const conversions are common regression points.

## Test/Build Signals
Run iterator and algorithm tests covering category dispatch, const conversion, proxy references, stream end states, and mixed iterator comparisons.
