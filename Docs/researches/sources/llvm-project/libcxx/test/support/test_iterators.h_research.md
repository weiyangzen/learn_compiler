# Research: sources/llvm-project/libcxx/test/support/test_iterators.h

## Purpose
Defines a comprehensive iterator fixture library for libc++ tests, covering legacy iterator categories, C++20 iterator concepts, sentinels, throwing/noexcept iterators, operation-counting adaptors, ADL customization, and proxy iterator behavior.

## Important APIs/Data Structures
Legacy and C++20 iterators include `cpp17_output_iterator`, `cpp17_input_iterator`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, `three_way_random_access_iterator`, `cpp20_input_iterator`, `cpp20_output_iterator`, `cpp20_random_access_iterator`, `contiguous_iterator`, and `three_way_contiguous_iterator`.

Exception and instrumentation fixtures include `ThrowingIterator`, `NonThrowingIterator`, `IteratorOpCounts`, `operation_counting_iterator`, `sentinel_wrapper`, and `sized_sentinel`. ADL and proxy support includes `adl::Iterator`, `rvalue_iterator`, `Proxy`, `ProxyIterator`, `ProxySentinel`, `ProxyRange`, proxy iterator aliases, `util::iterator_wrapper`, and `util::throw_on_move_iterator`.

## Control Flow
Iterator adaptors wrap an underlying iterator or pointer and forward dereference, increment, decrement, indexing, arithmetic, comparison, and `base` access according to the category they model. `ThrowingIterator` conditionally throws on configured operations after a countdown. `operation_counting_iterator` records movement and equality-comparison counts. `ProxyIterator` returns `Proxy<reference>` on dereference and customizes `iter_move` and `iter_swap` to model proxy-reference ranges correctly.

## Dependencies
Uses `<cassert>`, `<concepts>`, `<cstdint>`, `<iterator>`, `<ranges>`, `<stdexcept>`, `<type_traits>`, `<utility>`, `double_move_tracker.h`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
This is a central support header for algorithm, ranges, container, iterator-traits, sentinel, and exception-safety tests. Type-list aliases in namespace `types` provide ready-made iterator matrices for templated test suites.

## Risks
Many types intentionally delete comma operators or lack operations outside their target category, so accidental generic assumptions become compile failures. C++20-only sections are heavily constrained by concepts. The `rvalue_iterator` arithmetic implementation appears typo-prone because some operators refer to `tmp.it` rather than `tmp.it_`, so consumers may only instantiate supported paths.

## Test/Build Signals
Inline `static_assert`s check selected concept conformance. Downstream tests validate iterator behavior through compile-time constraints, runtime assertions, exception paths, operation counts, ADL `iter_move`/`iter_swap`, and constexpr execution.
