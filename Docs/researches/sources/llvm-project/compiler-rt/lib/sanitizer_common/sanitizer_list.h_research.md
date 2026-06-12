# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_list.h

## Purpose
`sanitizer_list.h` provides a minimal intrusive singly linked list for sanitizer runtimes. It is designed for low-overhead runtime internals, including TLS storage, where zero-initialized POD layout is important.

## Important APIs/Data Structures
- `IntrusiveList<Item>` stores `size_`, `first_`, and `last_`; `Item` must expose a mutable `next` member.
- Core operations are `clear`, `empty`, `size`, `push_back`, `push_front`, `pop_front`, `extract`, `front`, `back`, `append_front`, and `append_back`.
- `CheckConsistency` validates size, first/last invariants, and `last_->next == 0`.
- `IteratorBase<ItemTy>` supplies simple forward iteration for mutable and const list traversal.

## Control Flow
Push operations special-case the empty list and otherwise relink the head or tail. `pop_front` removes the first item and clears `last_` if the list becomes empty. `extract` removes a non-front item using a caller-provided predecessor. Append operations splice another list at the front or back, update size and endpoints, then clear the source list.

## Dependencies
The header only depends on `sanitizer_internal_defs.h` for `uptr` and `CHECK` macros. There are no allocator or libc dependencies.

## Integration Points
The list is suitable for sanitizer runtime queues, free lists, and TLS-local collections where object ownership is external. Its intrusive design lets allocators and thread registries avoid allocating wrapper nodes.

## Risks
The API assumes `Item::next` and does not own items. `extract` cannot remove the first element because it requires a non-null predecessor. Items already linked into another list are not guarded against double insertion. There is no internal synchronization, so callers must provide locking when sharing a list.

## Test/Build Signals
Useful tests cover zero-initialized empty state, push/pop order, append front/back with empty and non-empty lists, extraction of middle and tail items, iterator traversal, and `CheckConsistency` failure cases under debug checks.
