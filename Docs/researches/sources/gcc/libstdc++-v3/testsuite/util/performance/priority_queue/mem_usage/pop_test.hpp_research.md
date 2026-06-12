# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/priority_queue/mem_usage/pop_test.hpp

## Purpose
Defines a memory-usage test for priority queues that estimates retained memory after repeatedly popping down to a single element.

## Important APIs/Data Structures
- `pop_test<It>` stores an input iterator and the tested size sweep.
- `operator()(Cntnr)` uses `__gnu_test::tracker_allocator_counter` to compare aggregate allocation and deallocation counts before and after queue operations.
- XML reporting is done with `xml_result_set_performance_formatter`.

## Control Flow
- For each input size, the test advances an end iterator, records the tracker counter baseline, pushes all keys into a fresh container, then pops until one element remains.
- It samples the final allocation-minus-deallocation count, asserts that retained memory increased, and writes the delta as the reported metric.
- The test constructs a `tracker_allocator<char> alloc` object but relies on the static counter rather than the local variable itself.

## Dependencies
- `testsuite_allocator.h` for the tracker allocator counters.
- `performance/io/xml_formatter.hpp` and `common_type/priority_queue/string_form.hpp` for output metadata.
- `<iterator>`, `<cassert>`, and PBDS type utilities.

## Integration Points
- Intended for priority-queue implementations instantiated with the testsuite allocator instrumentation.
- Assumes the input iterator yields values with `.first`.
- Fits into the same XML result-set pipeline as other performance utilities.

## Risks
- If the tested container does not use the tracker allocator, the reported delta may be meaningless.
- The `assert(final_mem > init_mem)` encodes a specific memory-retention expectation and can fail for implementations that fully release memory on pop.
- The local `alloc` object is unused except as a cue that allocator instrumentation matters, which can confuse readers.

## Test/Build Signals
- Runtime success depends on linked allocator instrumentation from `testsuite_allocator.cc`.
- The reported metric is memory delta, not elapsed time, so downstream consumers must interpret it differently from timing tests.
- As a template header, coverage depends on external instantiation by a performance driver.
