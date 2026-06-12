# Research: sources/llvm-project/libcxx/include/__algorithm/search_n.h

## Purpose
Implements `std::search_n`, locating the first run of `count` consecutive elements matching a value under a predicate/projection.

## Important APIs/Data Structures
Defines `__search_n_forward_impl`, `__find_longest_suffix`, `__search_n_random_access_impl`, category-selected `__search_n_impl`, and public predicate/default `search_n`. Data structures include `pair<Iter,Iter>`, integral count conversion, predicates, projections, and iterator difference types.

## Control Flow
The public wrapper converts the count to an integral type and uses identity projection. Nonpositive count returns `first`. The forward implementation scans until a matching element then counts a run. The random-access implementation uses range length, skips impossible tails, and uses `__find_longest_suffix` to recover efficiently after partial matches.

## Dependencies
Depends on comparator helpers, iterator operations, identity, iterator traits, SFINAE/callability traits, invoke, integral conversion, and `pair`.

## Integration Points
Provides classic `<algorithm>` behavior and an internal projected form useful to ranges implementations. It aligns with libc++'s `_ClassicAlgPolicy` dispatch model.

## Risks
The count conversion and negative-count behavior are easy to break. Random-access recovery must avoid missing overlapping runs or reading past the sentinel. Predicate/projection invocation must preserve standard callability rules.

## Test/Build Signals
Tests should cover zero/negative counts, counts larger than the range, overlapping repeated values, custom predicate/projection, forward and random-access iterators, and returned iterator for both success and failure.
