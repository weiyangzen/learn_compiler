# Research: sources/gcc/libsanitizer/tsan/tsan_ilist.h

## Purpose
Defines a generic intrusive doubly linked list for TSan objects that need low-overhead queueing without external node allocations.

## Important APIs/Data Structures
- `class INode`: embedded linkage node with `next_` and `prev_`.
- `template <typename Base, INode Base::*Node, typename Elem = Base> class IList`
- Core methods: `PushFront`, `PushBack`, `Remove`, `PopFront`, `PopBack`, `Front`, `Back`, `Prev`, `Next`, `Size`, `Empty`, `Queued`.
- Conversion helpers: `ToNode`, `ToElem`.

## Control Flow
Each list owns a sentinel `node_` that points to itself when empty. Push operations splice an embedded node after a chosen anchor, remove unlinks it and nulls the node’s links, and pop helpers combine retrieval with removal. `Queued` infers membership from whether the embedded node has non-null links.

## Dependencies
Depends only on sanitizer internal definitions and does not require allocation support.

## Integration Points
Suitable for internal schedulers, work queues, or registries where TSan objects may appear on one or more lists using different embedded `INode` members.

## Risks
The `ToElem` pointer-arithmetic trick assumes standard-layout-like behavior and correct template arguments. Misusing the same node in multiple lists or removing an unqueued element will violate invariants caught only by debug checks.

## Test/Build Signals
Header-only usage is validated through the runtime structures that embed `INode`. Debug builds gain additional `DCHECK` coverage for queue invariants.
