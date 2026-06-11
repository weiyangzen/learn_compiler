# Research: sources/llvm-project/clang/lib/AST/ByteCode/DynamicAllocator.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/DynamicAllocator.h`
Purpose: Declares the dynamic allocation manager and its per-site bookkeeping structures.

Important symbols/configuration: `Form` encodes allocation shape; `Allocation` wraps owned raw memory and exposes `Block *`; `AllocationSite` groups all allocations produced by one source expression and tracks `NumAllocs` plus allocation form; `DescAllocator` is a `BumpPtrAllocator` for heap-created descriptors.

Dependencies: Builds on `Descriptor`, `InterpBlock`, LLVM containers, and `Expr` keys.

Integration role: Exposes the allocate/deallocate API consumed by the interpreter state and bytecode operations for `new`/`delete`.

Risks: Descriptor objects allocated from the bump allocator live until allocator teardown, so repeated dynamic array shapes can accumulate. The API assumes the caller passes the correct `Source`/`Block` pair on deallocation.

Study notes: Keep in mind there are two lifetimes here: descriptor lifetime via bump allocator, and block lifetime via per-allocation `unique_ptr`.
