# Research: sources/llvm-project/libc/src/__support/intrusive_list.h

## Purpose
Implements the minimal intrusive list operations needed for POSIX-style `insque` and `remque` semantics.

## Important APIs/Data Structures
- `IntrusiveList::insert(void *elem, void *prev)` inserts an element after `prev`, or initializes a singleton linear list if `prev` is null.
- `IntrusiveList::remove(void *elem)` unlinks an element from its neighbors.
- The private `IntrusiveNodeHeader` layout requires `next` and `prev` at the beginning of user elements.

## Control Flow
- Insert updates the previous node, optional next node, and the new element's prev/next links.
- Remove updates adjacent nodes but does not clear the removed element's own links.

## Dependencies
- Depends on `common.h` and namespace config for inline/namespace macros.
- No allocation, ownership, or type-safe wrapper is provided.

## Integration Points
- Supports libc queue functions where callers pass raw intrusive node storage.
- Works with linear doubly linked lists rather than the circular allocator lists in `freelist.h`.

## Risks
- The API trusts raw pointer layout; passing objects without the expected header corrupts memory.
- Removing an element not currently linked can corrupt arbitrary neighbors.

## Test/Build Signals
- Tests should verify insertion at head/singleton, insertion in the middle, tail insertion, and removal from head/middle/tail.
- Sanitizer tests are useful because misuse appears as memory corruption rather than typed errors.
