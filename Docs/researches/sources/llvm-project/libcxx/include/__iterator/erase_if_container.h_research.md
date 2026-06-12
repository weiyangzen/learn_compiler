# Research: sources/llvm-project/libcxx/include/__iterator/erase_if_container.h

## Purpose
Provides the shared implementation helper for container `erase_if` overloads.

## Important APIs/Data Structures
Defines internal template `__libcpp_erase_if_container(Container&, Predicate&)` returning the number of erased elements.

## Control Flow
The helper records the original size, iterates from begin to end, erases elements satisfying the predicate while preserving the iterator returned by erase, and otherwise increments. It returns the size delta.

## Dependencies
Uses container `begin`, `end`, `erase`, and `size`; relies on `size_t` and forwarding-compatible predicate invocation by direct call. Observed includes in this header: `__config`, `__undef_macros`.

## Integration Points
Shared by standard container-specific `erase_if` functions to avoid duplicating erase-loop logic.

## Risks
Predicate side effects and iterator invalidation are container-dependent; using the erase return value is essential. Size delta assumes `size()` is cheap and stable apart from erasures.

## Test/Build Signals
Cover sequence and associative containers, predicates that erase none/all/some, iterator validity through erase loops, return count correctness, and exception propagation from predicates.
