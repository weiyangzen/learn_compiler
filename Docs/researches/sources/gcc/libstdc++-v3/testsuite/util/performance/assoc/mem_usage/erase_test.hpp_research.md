# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/assoc/mem_usage/erase_test.hpp

## Purpose
This generic benchmark measures memory retained by associative containers after repeated erasure down to a single element.

## Important APIs/Data Structures
- Template class `erase_test<It>`.
- Call operator template `operator()(Cntnr)`.
- Uses `__gnu_test::tracker_allocator_counter` and `tracker_allocator<char>` to approximate memory in use.
- Emits results through `xml_result_set_performance_formatter`.

## Control Flow
- For each tested input size, it advances iterator endpoints to build a container from a prefix of the input sequence.
- Records allocation minus deallocation count before construction and after erasing until only one element remains.
- Asserts memory usage after erasure remains above the initial baseline and reports the delta.

## Dependencies
- Includes iterator support, testsuite allocator tracking, PBDS type utilities, XML formatter support, and associative `string_form`.

## Integration Points
- Used by PBDS performance harnesses to compare memory behavior of associative container implementations under erase workloads.

## Risks
- The memory metric is allocator-operation count delta, not bytes, so it is a coarse proxy.
- It assumes the container supports construction from an iterator range and erasure by value through `*cntnr.begin()`.

## Test/Build Signals
- No standalone main here.
- Benchmark output is XML result rows keyed by container string form and input size.
