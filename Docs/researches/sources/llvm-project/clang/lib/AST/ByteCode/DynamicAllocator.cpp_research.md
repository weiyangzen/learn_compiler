# Research: sources/llvm-project/clang/lib/AST/ByteCode/DynamicAllocator.cpp

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/DynamicAllocator.cpp`
Purpose: Implements runtime heap allocation tracking for constexpr-evaluated `new`/`delete`-style operations.

Important symbols/configuration: `cleanup()` destroys all live allocations and nulls pointers as a final safety step; overloads of `allocate()` build array descriptors on demand for primitive or composite elements; `deallocate()` finds an allocation by source expression and block, invokes dtors, and either erases it or moves it to `DeadAllocations` if outstanding pointers still exist.

Dependencies: Uses `DynamicAllocator`’s descriptor pool, `Block`, `Descriptor`, `InterpState`, and source `Expr` identity as the allocation-site key.

Integration role: This is the dynamic-memory subsystem used by the interpreter when constexpr evaluation permits dynamic allocation tracking.

Risks: Allocation-site bookkeeping is keyed by `Expr *`, so semantic uniqueness depends on AST identity. Dead-but-still-pointed-to allocations are intentionally retained, meaning lifetime diagnostics rely on `DeadFlag` rather than actual release.

Study notes: The `Form` enum (`NonArray`, `Array`, `Operator`) matters because it influences initial `Lifetime` state of the top-level inline descriptor.
