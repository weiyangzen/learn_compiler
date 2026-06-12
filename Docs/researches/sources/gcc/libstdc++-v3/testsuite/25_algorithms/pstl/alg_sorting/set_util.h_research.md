# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/pstl/alg_sorting/set_util.h

## Purpose
Helper-only source for PSTL set-operation tests. It supplies reusable heterogeneous wrapper types and a shared randomized driver used by the concrete `set_*` test translation units.

## Important APIs/Data Structures
`TestUtils::Num<T>` is the core heterogeneous wrapper; it defines cross-type `<`, implicit conversion to `Num<T1>`, and equality so set algorithms can be exercised with unlike value types. `test_set_op<Operation, T1, T2, Compare>` is the reusable driver that builds sorted `Sequence` inputs and dispatches a supplied operation through `invoke_on_all_policies`.

## Control Flow
`test_set_op` seeds `rand()`, iterates over growing `n` and `m` sizes, constructs two `Sequence` objects, sorts both with the supplied comparator, and invokes the concrete operation under every supported execution policy. The header contributes flow only when included by the set-operation test TUs.

## Dependencies
This header is dependency-light by design and assumes it is included from PSTL tests that already bring in `Sequence`, `invoke_on_all_policies`, `<algorithm>`, and related scaffolding. Its real dependency is the surrounding `TestUtils` environment.

## Integration Points
The file integrates with libstdc++'s PSTL/TBB test lane rather than the general algorithm harness. Its dg contract is `No dg directives in the source body.`, and successful completion is reported through `done()`/`EXPECT_*` instead of `VERIFY`.

## Risks
Because this file is helper-only, failures may surface indirectly in downstream set-operation tests rather than here, which can hide the source of a defect.

## Test/Build Signals
Policy coverage: `invoke_on_all_policies` appears `1` time(s).
