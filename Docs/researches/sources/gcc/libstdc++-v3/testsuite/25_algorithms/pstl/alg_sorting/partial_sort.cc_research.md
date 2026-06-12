# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/pstl/alg_sorting/partial_sort.cc

## Purpose
Runtime validation for PSTL partial sort: the test compares execution-policy overloads against the serial standard algorithm across varying sequence sizes, iterator constness, and representative value types.

## Important APIs/Data Structures
Key local scaffolding is `struct Num, struct test_brick_partial_sort, struct test_non_const`, which packages per-policy checks and any helper wrappers used to compare results or track moves/lifetimes. The dominant helpers are `Sequence<T>`, `invoke_on_all_policies`, and `test_algo_basic_*`/`invoke_if` from `pstl/test_utils.h`, which drive iterator-category coverage and non-const functor probes. Algorithm entry points observed in the file include `partial_sort, sort`, with serial `std::` calls used as the expected baseline for policy-based overloads.

## Control Flow
`main()` selects representative value types and finishes by printing `done()`. The core path is a size-growth loop that expands from tiny edge cases to large ranges using multiplicative steps. Each scenario computes an expected serial result, dispatches the policy-based overloads through `invoke_on_all_policies`, and compares effects and returned iterators with `EXPECT_*` assertions. Most files end with a small `test_non_const` probe to ensure policy overloads accept non-const predicates or comparators where supported.

## Dependencies
Direct dependencies are "pstl/pstl_test_config.h", <cmath>, "pstl/execution", "pstl/algorithm", <execution>, <algorithm>, "pstl/test_utils.h". The file relies heavily on PSTL testsuite infrastructure such as `pstl/pstl_test_config.h` and `pstl/test_utils.h`, plus `<execution>`/`<algorithm>` or the standalone PSTL headers selected by the preprocessor.

## Integration Points
The file integrates with libstdc++'s PSTL/TBB test lane rather than the general algorithm harness. Its dg contract is `dg-options "-ltbb"; dg-do run {target c++17; dg-timeout-factor 3; dg-require-effective-target tbb_backend; dg-xfail-run-if "see PR 90276" {debug_mode`, and successful completion is reported through `done()`/`EXPECT_*` instead of `VERIFY`.

## Risks
Coverage is broad on size and policy combinations, but it is still black-box: it does not prove internal scheduling, stability beyond what is asserted, or backend-specific performance characteristics. The test checks selected move/lifetime invariants but still cannot prove absence of all accidental extra moves or temporaries across implementations.

## Test/Build Signals
dg directives: `dg-options "-ltbb"; dg-do run {target c++17; dg-timeout-factor 3; dg-require-effective-target tbb_backend; dg-xfail-run-if "see PR 90276" {debug_mode`. Assertion style: `2` `EXPECT_*` checks from the PSTL harness. Policy coverage: `invoke_on_all_policies` appears `1` time(s). Iterator/predicate sanity signal: `test_algo_basic_*` appears `1` time(s).
