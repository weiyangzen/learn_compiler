# Research: sources/llvm-project/libcxx/test/support/nasty_containers.h

## Purpose
Defines wrapper containers and a mutex-like type that poison address-of or comma operations to catch tests and library code relying on unsafe operations.

## Important APIs/Data Structures
`nasty_vector<T>` wraps `std::vector<T>`, `nasty_list<T>` wraps `std::list<T>`, and `nasty_mutex` supplies lock/unlock APIs. The containers re-expose common typedefs and container operations.

## Control Flow
Most member functions forward directly to the nested standard container. The custom `operator&` overloads assert false, and `nasty_mutex` also poisons comma usage.

## Dependencies
Uses `<cassert>`, `<cstddef>`, `<vector>`, `<list>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
Container adaptor, lock, and generic algorithm tests use these types to verify use of `std::addressof` and avoid accidental overloaded-operator selection.

## Risks
The wrappers are incomplete substitutes for the full containers; only forwarded operations present in the header are supported. Taking their address intentionally fails.

## Test/Build Signals
Downstream runtime assertions reveal bad address-of or comma usage. C++20 tests also get defaulted comparison coverage through forwarded comparisons.
