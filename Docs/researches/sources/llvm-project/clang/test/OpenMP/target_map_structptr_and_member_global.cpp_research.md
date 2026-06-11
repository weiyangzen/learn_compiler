# Research: sources/llvm-project/clang/test/OpenMP/target_map_structptr_and_member_global.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_structptr_and_member_global.cpp`
Purpose: verifies mapping of a global struct pointer `ps` and member expressions like `ps->y`, including combined clauses and contiguous-member coalescing.

- Important symbols: `struct S { short x; int y; int *p; };`, globals `S s, *ps`, functions `f1`..`f5`.
- Cases covered:
  - `f1`: `map(to: ps)` maps only the pointer object.
  - `f2`: `map(to: ps->y)` maps the member plus an `ATTACH` from `ps`.
  - `f3`/`f4`: combined `ps` and `ps->y`, order-independent.
  - `f5`: `map(to: ps->y, ps, ps->x)` forces Clang to create an `ALLOC` span beginning at `x` and covering through `y`, then member-of entries for both fields, plus attach.
- FileCheck globals assert exact sizes/maptypes; `f5` additionally checks dynamic size computation from pointer arithmetic between `x` and one-past-`y`.
- Function IR checks validate how baseptrs/ptrs are populated: sometimes `@ps`, sometimes loaded pointee base, sometimes member GEPs.
- Dependencies: OpenMP struct-member mapping rules, contiguous-section coalescing, attach semantics, runtime map-type bit encodings.
- Integration role: regression coverage for address calculation and map-entry grouping when a pointer base and one or more members appear together.
- Risks/study notes: `f5` is the most ABI-sensitive case here; any change in field-span coalescing, member ordering, or size computation will trip this test.
