# Research: sources/gcc/libstdc++-v3/src/c++98/list-aux-2.cc

## Purpose
This file provides backward-compatibility definitions for older exported `std::_List_node_base` member names used by shared-library clients.

## Important APIs/Data Structures
- Compatibility `struct _List_node_base`
- `_M_transfer`, `_M_reverse`, `_M_hook`, `_M_unhook`
- `_GLIBCXX_SHARED` gate

## Control Flow
The methods are straightforward intrusive-list primitive operations:
- `_M_transfer` splices `[first, last)` before `this`
- `_M_reverse` swaps next/prev links around the circular list
- `_M_hook` inserts a node before a position
- `_M_unhook` removes a node from the list
Compilation happens only for shared-library builds.

## Dependencies
- `<bits/move.h>` for `std::swap`

## Integration Points
- Exists for ABI compatibility with previous symbol names/layouts rather than for new libstdc++ internals.
- Similar logic appears in newer namespace/versioned list support files.

## Risks
- Pointer-link manipulation is inherently corruption-prone if invariants are violated by callers.
- Compatibility copies must stay behaviorally aligned with the main list implementation.

## Test/Build Signals
- `_GLIBCXX_SHARED` is the main build gate.
- ABI/link compatibility tests are more relevant than feature tests here.
