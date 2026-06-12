# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/stable.sort/pstl.stable_sort.pass.cpp

## Purpose
This PSTL test validates execution-policy overloads of `std::stable_sort`, including default and comparator forms. It checks basic sorted output, preservation of equivalent-element order, SFINAE behavior, move-only values, and not-default-constructible values.

## Important APIs/data structures
Important APIs are `std::stable_sort(policy, first, last)` and `std::stable_sort(policy, first, last, comp)`. It uses `EXECUTION_POLICY_SFINAE_TEST(stable_sort)`, `OrderedValue` to track stable order, `test_one`, and `Test<Iter>` over concatenated random-access iterator lists.

## Control flow
Compile-time SFINAE assertions ensure the policy overload participates only for valid policy signatures. Each policy/iterator instantiation checks empty through repeating integer sequences. Stability is then verified with `OrderedValue` arrays whose equality ignores `original_order`, and a descending comparator case confirms stable grouping under `std::greater`.

## Dependencies
Depends on `<algorithm>`, `<array>`, `<atomic>`, `<cassert>`, `<iterator>`, `<vector>`, `MoveOnly.h`, and libc++ policy/iterator/type-list test support. It is disabled before C++17 and when incomplete PSTL support is unavailable.

## Integration points
The file covers libc++'s PSTL stable-sort bridge and ensures policy overloads do not regress stability or type support compared with the sequential algorithm.

## Risks
Potential risks include PSTL backends using an unstable sort internally, requiring default construction, mishandling move-only values, or accepting invalid policy signatures. The test checks correctness but not parallel ordering under very large workloads.

## Test/build signals
Pass requires successful SFINAE `static_assert`s and runtime assertions for every policy/iterator/value instantiation.
