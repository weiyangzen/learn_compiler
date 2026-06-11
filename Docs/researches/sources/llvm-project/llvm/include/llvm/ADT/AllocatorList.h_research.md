# Research: sources/llvm-project/llvm/include/llvm/ADT/AllocatorList.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/AllocatorList.h`
Purpose: `std::list`-like container backed by an LLVM allocator, usually for arena allocation patterns with local ownership.

Important symbols/configuration:
- Template `AllocatorList<T, AllocatorT>` privately inherits the allocator and stores nodes in `simple_ilist<Node>`.
- `Node` wraps `T` and `ilist_node`.
- `Cloner` and `Disposer` integrate `simple_ilist` cloning/erasure with allocator-managed construction/destruction.
- Alias `BumpPtrList<T>` specializes for `BumpPtrAllocator`.

Dependencies:
- Built on `ilist_node`, `simple_ilist`, iterator adapters, and `llvm/Support/Allocator.h`.

Integration role:
- Lets LLVM subsystems keep stable intrusive-list structure while owning element storage through bump allocators or similar region allocators.
- Good fit where node allocation strategy matters more than standard allocator interoperability.

Risks:
- Copy assignment clones nodes but does not explicitly reset allocator state first; correctness depends on `cloneFrom` disposal behavior.
- `resetAlloc()` requires `empty()` and asserts otherwise; misuse with bump allocators could invalidate outstanding storage assumptions.
- No `splice()` by design because allocator ownership makes cross-list node transfer unsafe.

Study notes:
- This is not a general-purpose STL allocator container; it is an ownership wrapper around intrusive list mechanics.
- The private allocator inheritance is an optimization pattern to exploit empty-base optimization and direct placement `new (getAlloc())`.
