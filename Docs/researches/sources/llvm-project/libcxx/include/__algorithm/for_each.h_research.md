# Research: sources/llvm-project/libcxx/include/__algorithm/for_each.h

## Purpose

`for_each.h` implements the internal projected `for_each` primitive and the public `std::for_each` wrapper.

## Important APIs/Data Structures

`__for_each` dispatches to `__dispatch_for_each`, segmented-iterator traversal through `__for_each_segment`, or a simple invoke loop; `for_each` returns the function object. Visible declarations/signals in this header include `_InputIterator`, `_Sent`, `_Func`, `_Proj`, `__for_each`, `__for_each_segment`, `__invoke`, `for_each`.

## Control Flow

The control path first checks specialized algorithm dispatch, then segmented iterators, then applies `func(proj(*it))` for each element.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/for_each_segment.h`, `__algorithm/specialized_algorithms.h` and support headers `__config`, `__functional/identity.h`, `__iterator/segmented_iterator.h`, `__type_traits/invoke.h`, `__type_traits/is_same.h`.

## Integration Points

It is reused by generation algorithms and range wrappers as the canonical side-effect traversal implementation.

## Risks

Stateful function objects must be preserved and returned correctly; specialized dispatch and segmented recursion must not change observable call order.

## Test/Build Signals

Signals include tests for returned functor state, projection invocation order, segmented iterators, constexpr support, and specialized algorithm dispatch.
