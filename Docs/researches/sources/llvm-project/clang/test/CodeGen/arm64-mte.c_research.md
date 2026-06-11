# Research: sources/llvm-project/clang/test/CodeGen/arm64-mte.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-mte.c`
Purpose: tests ACLE Memory Tagging Extension intrinsics and overload behavior. Important symbols are `create_tag*`, `increment_tag*`, `exclude_tag*`, `get_tag*`, `set_tag1`, and the pointer-difference helpers; configuration is either global `+mte` or per-function `__attribute__((target("mte")))`. Dependencies are `arm_acle.h`, `ptrdiff_t`, and LLVM AArch64 MTE intrinsics like `irg`, `addg`, `gmi`, `ldg`, `stg`, `subp`. Integration role: ensures builtin lowering preserves pointee types while emitting the right tag-manipulation intrinsics and integer promotions. Risk/study note: NULL-handling and comparison/promotion behavior in `__arm_mte_ptrdiff` are explicitly part of the contract here.
