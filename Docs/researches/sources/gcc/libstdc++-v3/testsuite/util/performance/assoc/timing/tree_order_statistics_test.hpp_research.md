# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/assoc/timing/tree_order_statistics_test.hpp

## Purpose
Implements a timing test for order-statistics queries on tree-like associative containers, with a fallback path for containers that do not expose PBDS order-statistics APIs.

## Important APIs/Data Structures
- `detail::order_statistics_functor<Cntnr, Native>` has two variants.
- The `Native=true` specialization calls `order_of_key` and uses `tree_supports_order_statistics<Cntnr>::value` in a `PB_DS_STATIC_ASSERT`.
- The `Native=false` specialization emulates rank queries with `find` plus `std::distance`.
- `tree_order_statistics_test<Support_Order_Statistics>` owns the sweep parameters `m_vn`, `m_vs`, `m_vm`.

## Control Flow
- For each tested size, the driver constructs a container and inserts values `0..v-1`.
- It then builds the appropriate functor specialization and times it through `timing_test_base`.
- The native path iterates over all elements and checks that `order_of_key` never exceeds the container size; the fallback computes the same notion by linear distance from `begin()`.
- Results are normalized by element count and streamed as XML.

## Dependencies
- `timing_test_base.hpp`, `xml_formatter.hpp`, and `common_type/assoc/string_form.hpp`.
- `ext/pb_ds/detail/type_utils.hpp` for PBDS type utilities and static-assert support.
- `<iterator>` and `<cstdlib>` for traversal and `std::abort`.

## Integration Points
- Designed for PBDS tree containers but can benchmark non-order-statistics containers through the fallback specialization.
- Assumes the container supports insertion from integer-like values cast to `Cntnr::value_type`.
- The template boolean `Support_Order_Statistics` is part of the test configuration, not auto-detected.

## Risks
- The fallback path is algorithmically much slower, so comparing its numbers against native PBDS order-statistics support can be misleading.
- Construction assumes integer values can be cast directly to `Cntnr::value_type`, which is only valid for the expected test types.
- `std::abort` is used as the failure path, so bad behavior terminates the whole process instead of reporting a structured failure.

## Test/Build Signals
- Compile-time validation occurs for the native specialization via `PB_DS_STATIC_ASSERT`.
- Runtime success is implicit: no return value is checked, and the main signal is absence of abort plus XML output.
- The file is header-only and must be instantiated by an external performance harness to be covered.
