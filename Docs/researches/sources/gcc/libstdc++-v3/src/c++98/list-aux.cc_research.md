# Research: sources/gcc/libstdc++-v3/src/c++98/list-aux.cc

## Purpose
This file provides older compatibility definitions for `std::_List_node_base` operations with the pre-underscored member names used by earlier libstdc++ ABIs.

## Important APIs/Data Structures
- Compatibility `struct _List_node_base`
- `swap`, `transfer`, `reverse`, `hook`, `unhook`
- Intrusive doubly-linked circular list pointers `_M_next` and `_M_prev`

## Control Flow
Each function directly rewires list links:
- `swap` handles empty/non-empty combinations and reanchors sentinel nodes.
- `transfer` removes a node range from one position and splices it before `this`.
- `reverse` iterates once around the circular list swapping next/prev.
- `hook` inserts a single node.
- `unhook` removes a single node.

## Dependencies
- `<bits/move.h>` for `std::swap`

## Integration Points
- Used as a compatibility-symbol source, including by `list_associated.cc` which wraps it in `__cxx1998`.
- Mirrors logic in the main `list.cc` implementation but targets older exported names.

## Risks
- Any pointer-link bug corrupts the entire container.
- Because this is compatibility code, it can easily diverge from the primary implementation if not maintained carefully.

## Test/Build Signals
- Best validated by ABI tests and by behavioral equivalence with current list splice/reverse primitives.
