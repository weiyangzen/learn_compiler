# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-malloc.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-malloc.c`
- Purpose: optimization-oriented sanity tests for `__malloc31` allocations used through both `__ptr32` and normal pointers.
- Important symbols/config: `test_1` through `test_4` check looped loads/stores, assignment between pointer widths, mutation through aliased pointers, and equality comparisons; all are validated by optimized constant/summary returns.
- Dependencies/integration: depends on z/OS `__ptr32` lowering plus optimizer reasoning over addrspace casts and aliasing from `__malloc31`.
- Risks/study notes: the tests mostly assert semantic equivalence rather than exact casts. If address-space casts inhibit optimization or alias analysis, these constant-return expectations would fail.
