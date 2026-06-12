# Research: sources/gcc/libstdc++-v3/src/c++98/list.cc

## Purpose
This file implements the core intrusive node operations for the current `std::list` internals in `std::__detail::_List_node_base`.

## Important APIs/Data Structures
- `__detail::_List_node_base::swap`
- `_M_transfer`
- `_M_reverse`
- `_M_hook`
- `_M_unhook`
- Sentinel-based circular doubly-linked list structure

## Control Flow
The file contains low-level list algorithms:
1. `swap` handles empty/empty, empty/non-empty, and non-empty/non-empty sentinel exchanges.
2. `_M_transfer` asserts a non-empty transfer range and splices it before `this`.
3. `_M_reverse` walks the circular structure swapping pointers in place.
4. `_M_hook` inserts one node before a position.
5. `_M_unhook` removes one node by reconnecting neighbors.

## Dependencies
- `<list>`
- `std::swap`
- `__glibcxx_assert` in `_M_transfer`

## Integration Points
- These primitives underpin higher-level `std::list` operations implemented in headers.
- Shared conceptual logic with the compatibility sources, but this file is the current namespace/versioned implementation.

## Risks
- Entirely pointer-manipulation driven; invariant breakage is severe and non-local.
- Debug assertions only cover some misuse.

## Test/Build Signals
- Valuable tests are splice, swap, reverse, insert, erase, and empty-list edge cases, especially with debug assertions enabled.
