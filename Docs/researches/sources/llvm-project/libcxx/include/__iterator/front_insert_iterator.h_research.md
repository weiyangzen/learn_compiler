# Research: sources/llvm-project/libcxx/include/__iterator/front_insert_iterator.h

## Purpose
Implements `std::front_insert_iterator` and `std::front_inserter` for output insertion through `push_front`.

## Important APIs/Data Structures
Defines `front_insert_iterator<Container>` with assignment from value lvalue/rvalue, no-op dereference/increment, and helper `front_inserter(Container&)`.

## Control Flow
The adaptor stores a container pointer and assignment calls `container->push_front(...)`; all iterator movement operators return `*this`.

## Dependencies
Uses output iterator tags, `addressof`, move support, and container `value_type`. Observed includes in this header: `__config`, `__cstddef/ptrdiff_t.h`, `__iterator/iterator.h`, `__iterator/iterator_traits.h`, `__memory/addressof.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20, C++03 compatibility.

## Integration Points
Used by algorithms writing to the front of deque/list-like containers.

## Risks
Requires `push_front`; algorithms using it with containers lacking front insertion fail. Repeated insertions reverse the apparent copied order compared with back insertion.

## Test/Build Signals
Exercise deque/list containers, lvalue and rvalue insertion, algorithm copy behavior, order effects, and no-op dereference/increment.
