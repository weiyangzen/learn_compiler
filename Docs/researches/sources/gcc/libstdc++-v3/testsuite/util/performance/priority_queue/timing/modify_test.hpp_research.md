# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/priority_queue/timing/modify_test.hpp

## Purpose
Measures priority-queue key-update cost by comparing push-only time against push-plus-modify time across container categories.

## Important APIs/Data Structures
- `detail::push_functor<It, Cntnr, Tag>` and `detail::push_modify_functor<It, Cntnr, Tag>` provide category-sensitive implementations.
- Specializations exist for generic PBDS point-iterator queues, `binary_heap_tag`, and the testsuite `native_pq_tag`.
- `modify_test<It>` stores input sweep parameters and a `m_modify_up` flag used to choose the update target value.

## Control Flow
- For each tested size, the driver times pushing all values into a fresh queue.
- It then computes a candidate modification value by scanning the input range and comparing with `Cntnr::get_cmp_fn()`, using `m_modify_up` to choose whether to move keys upward or downward in heap order.
- A second functor repeats the push phase and then modifies every stored handle or matching element, depending on queue category.
- The benchmark reports the nonnegative difference between push-plus-modify and push-only time, normalized by element count.

## Dependencies
- `timing_test_base.hpp`, `xml_formatter.hpp`, `common_type/priority_queue/string_form.hpp`.
- PBDS type tags from `ext/pb_ds/detail/type_utils.hpp`.
- `<iterator>` and, implicitly, `std::vector` via specializations.

## Integration Points
- Native PBDS priority queues use point iterators and `modify(handle, value)`.
- `binary_heap_tag` falls back to scanning iterators until it finds a matching value.
- `native_pq_tag` relies on a container-specific `modify(old_value, new_value)` interface provided elsewhere in the testsuite.

## Risks
- Matching by equality in the binary-heap specialization can behave poorly with duplicates and makes complexity data dependent.
- The benchmark assumes `get_cmp_fn()` is available on the queue type.
- The include guard is `PB_DS_JOIN_TEST_HPP`, which is a copy-paste mismatch and can cause accidental collisions with other headers.

## Test/Build Signals
- Build-time validation is strong because each specialization requires a distinct API surface.
- Runtime output is XML only; no explicit correctness check verifies that modifications preserve heap invariants.
- The presence of container-category specializations signals that this file is a benchmark adapter layer, not a generic algorithm implementation.
