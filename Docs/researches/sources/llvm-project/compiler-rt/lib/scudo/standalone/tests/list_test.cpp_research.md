# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/list_test.cpp

## Purpose
This file validates Scudo intrusive singly and doubly linked list templates for both pointer-linked items and compact index-linked items.

## Important APIs/Data Structures
Local item types are `ListItemLinkedWithPtr` with `Next`/`Prev` pointers and `ListItemLinkedWithIndex` with `Next`/`Prev` indices plus `EndOfListVal`. The tests instantiate `scudo::SinglyLinkedList<T>` and `scudo::DoublyLinkedList<T>`, using `clear`, `init`, `push_back`, `push_front`, `pop_front`, `front`, `back`, `size`, `empty`, `checkConsistency`, iteration, `extract`, `insert`, `append_back`, and `remove`.

## Control Flow
`testListCommon` exercises shared list behavior and iterator order. `testSinglyLinkedList` covers extraction by previous/current nodes, insertion, appending another list, and empty append behavior. `testDoublyLinkedList` covers middle/tail removal and insertion before an existing node. Each public `TEST` instantiates the helpers for the supported list/item combinations.

## Dependencies
The file includes `list.h`, `tests/scudo_unit_test.h`, and `<array>`. The list implementation is header-only from the test's perspective.

## Integration Points
Scudo uses intrusive lists for allocator free lists, release tracking, quarantine batches, and cached block management. These tests ensure list primitives preserve order and structural consistency before allocator tests depend on them.

## Risks
The tests focus on small fixed lists and do not cover corrupted nodes, duplicate insertion, or large-list performance. Index-linked behavior depends on `init(Items, sizeof(Items))`; misuse with mismatched backing storage would not be caught here.

## Test/Build Signals
Passing tests confirm both pointer and compact-index link modes compile and maintain front/back/size invariants through common mutations. `checkConsistency` failures provide direct signals for linkage regressions.
