# Research: sources/gcc/libstdc++-v3/include/bits/stl_numeric.h

## Purpose
`bits/stl_numeric.h` implements libstdc++'s classic numeric algorithms backing `<numeric>`. In this file the focus is sequential range-processing primitives: `iota`, `accumulate`, `inner_product`, `partial_sum`, and `adjacent_difference`, each expressed as small iterator-driven loops with concept checks and C++20 move-aware accumulation behavior.

## Important APIs/Data Structures
- `iota(_ForwardIterator, _ForwardIterator, _Tp)`: assigns an incrementing value sequence into a writable forward range.
- `accumulate` overloads: fold an input range into an initial value using either `operator+` or a caller-provided binary operation.
- `inner_product` overloads: traverse two ranges in lockstep, combining pairwise products or a caller-provided transformation with an accumulation operation.
- `partial_sum` overloads: emit prefix aggregates into an output iterator, either with `operator+` or a custom binary operation.
- `adjacent_difference` overloads: emit the first value unchanged and then the per-element difference or custom binary-op result between adjacent inputs.
- `_GLIBCXX_MOVE_IF_20`: internal macro that changes accumulation expressions to use `std::move` in C++20-and-later builds to match defect-resolution behavior.

## Control Flow
- Every algorithm is a straight-line iterator loop with light preamble validation. Concept macros check iterator categories and valid ranges before execution.
- `iota` walks `[first,last)`, writes the current value, then pre-increments the seed value each iteration.
- `accumulate` initializes from `__init` and updates it in-order for every input element. The custom-op overload substitutes `__binary_op(init, *first)` for the default `init + *first`.
- `inner_product` advances two input iterators together. The simple overload computes `init + (*first1 * *first2)`, while the custom overload computes `binary_op1(init, binary_op2(*first1, *first2))`.
- `partial_sum` and `adjacent_difference` special-case an empty range, then seed a local `_ValueType` from the first input element. They write that seed to the output and update it as they scan forward, incrementing the output iterator in lockstep.
- C++20 move-aware accumulation is threaded into `accumulate`, `inner_product`, `partial_sum`, and `adjacent_difference` through `_GLIBCXX_MOVE_IF_20` or `_GLIBCXX_MOVE`, reducing unnecessary copies for movable accumulator types.

## Dependencies
- Includes `bits/concept_check.h` for iterator/category requirements, `debug/debug.h` for debug-range validation hooks, and `bits/move.h` for move utilities/macros.
- Relies on `iterator_traits`, namespace versioning macros, and algorithm namespace partitioning supplied elsewhere in libstdc++.
- No container-specific structures appear here; the algorithms are purely iterator-based and integrate with any type satisfying the required concepts.

## Integration Points
- `<numeric>` exposes these algorithms publicly by including this internal header.
- The functions are generic over user iterators, value types, and binary operations, so they integrate broadly with containers, iterator adaptors, and custom arithmetic-like types.
- The move-aware macro ties this header to standard defect resolutions and language-version policy, ensuring behavior aligns with the rest of libstdc++ in C++20+ builds.

## Risks
- These are simple loops, but semantic bugs are easy to introduce through small changes in iterator advancement order, output writes, or accumulator move semantics.
- `inner_product` assumes the second range is long enough for the first range; the function does not validate the second bound locally.
- Because `_ValueType` is taken from `iterator_traits<_InputIterator>::value_type`, proxy iterators or expensive value copies can behave differently than users expect if changed incautiously.
- Custom binary operations can throw, and any change to move behavior can affect exception safety or observable moved-from states for accumulator objects.

## Test/Build Signals
- Concept and debug-range checks are the primary local validation signals; invalid iterator categories or ranges should fail at compile time or in debug builds.
- Useful runtime tests include empty and singleton ranges, move-only or expensive accumulator types under C++20+, custom binary operations, overlapping input/output patterns for `partial_sum` and `adjacent_difference`, and heterogeneous numeric types.
- The language-mode switch around `_GLIBCXX_MOVE_IF_20` means C++17 and C++20 builds should both be exercised to catch behavioral differences in accumulation expressions.
- Because the implementation is header-only and inline, compile coverage across many iterator categories is as important as runtime result checking.
