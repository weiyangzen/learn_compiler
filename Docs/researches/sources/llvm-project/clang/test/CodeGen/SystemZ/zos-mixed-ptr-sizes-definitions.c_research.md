# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-definitions.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-definitions.c`
- Purpose: verifies how `__ptr32` declarations are represented on z/OS versus Linux with `-fzos-extensions`.
- Important symbols/config: `ptr32_declarations()` allocates locals `p1`-`p9` spanning different placements of `__ptr32` across pointer levels. `PTR32-ZOS` expects `ptr addrspace(1)` and 4-byte alignment for true 31-bit pointers; Linux checks confirm no addrspace lowering and ordinary `ptr` allocas.
- Dependencies/integration: validates frontend type lowering into LLVM address spaces, which is foundational for later mixed-pointer arithmetic and casts.
- Risks/study notes: placement of `__ptr32` binds to a specific pointer level, not the pointee type. This file is a compact map of that grammar.
