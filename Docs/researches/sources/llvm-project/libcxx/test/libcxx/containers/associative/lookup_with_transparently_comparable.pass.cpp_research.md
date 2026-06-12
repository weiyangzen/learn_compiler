# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/lookup_with_transparently_comparable.pass.cpp

## Purpose
Verifies a libc++ QoI extension where some ordered associative lookup on `std::string` keys avoids constructing a temporary `std::string` even without an explicitly transparent comparator.

## Important APIs/Data Structures
Template `test<Container>` calls `find` and C++20 `contains` with a `const char*` key longer than SSO. `globalMemCounter` from `count_new.h` checks allocation count. `map::at` is tested separately.

## Control Flow
For each lookup, the test resets allocation tracking, performs the lookup on empty or populated maps, and asserts zero allocations. Several other operations and container types are left as TODO comments.

## Dependencies
Includes `<cassert>`, `<functional>`, `<map>`, `<set>`, `<string>`, `count_new.h`, and `test_macros.h`; unsupported before C++14.

## Integration Points
Touches heterogeneous lookup optimization in libc++ ordered containers for string keys and selected comparators.

## Risks
Coverage is deliberately narrow: currently `std::map<std::string, int>` and `std::greater<std::string>` cases, with multimap/set and bound operations not enabled.

## Test/Build Signals
Runtime pass relies on `globalMemCounter.checkNewCalledEq(0)` after each lookup.
