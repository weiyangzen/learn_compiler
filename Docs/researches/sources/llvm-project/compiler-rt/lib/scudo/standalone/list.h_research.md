# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/list.h

## Purpose
`list.h` implements intrusive singly and doubly linked lists for Scudo allocator metadata, with support for both pointer links and compact index links.

## Important APIs/data structures
`LinkOp<T>` abstracts link access. The pointer specialization reads `Next`/`Prev` directly; the index specialization maps `Next`/`Prev` indices through a base array and `EndOfListVal`. `IteratorBase`, `IntrusiveList`, `SinglyLinkedList`, and `DoublyLinkedList` provide list traversal and mutation.

## Control flow
Lists are zero-initializable. Singly linked lists support push front/back, pop front, insert, extract, and append. Doubly linked lists support push front/back, insert before, pop front, and remove. Consistency checks walk links and verify expected size/end state.

## Dependencies
It depends on `internal_defs.h` for checks and `type_traits.h` for pointer/type detection.

## Integration points
`primary32.h` uses `SinglyLinkedList` for `BatchGroup` and `Batch` free-list structures. Other allocator components can use these containers without dynamic allocation.

## Risks
Intrusive lists require node types to provide valid `Next` and optionally `Prev` fields. The index specialization needs `init()` with the correct base and size. Corrupted doubly linked list pointers are aggressively checked because they could otherwise create write primitives.

## Test/build signals
Allocator free-list tests and primary allocator stress tests validate list behavior. Debug checks and corruption tests should exercise consistency and removal checks.
