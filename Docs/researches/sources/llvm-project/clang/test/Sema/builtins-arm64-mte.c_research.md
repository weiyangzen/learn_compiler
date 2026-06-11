# Research: sources/llvm-project/clang/test/Sema/builtins-arm64-mte.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm64-mte.c`
Purpose: semantic validation for ARMv8.5-A Memory Tagging Extension intrinsics exposed via `<arm_acle.h>`. Important symbols cover `__arm_mte_create_random_tag`, `increment_tag`, `exclude_tag`, `get_tag`, `set_tag`, and `ptrdiff`, with C/C++-split expectations for qualifier-preserving return types and one `NO_MTE` fallback ensuring feature gating emits “needs target feature mte”. Dependencies/config: arm64 ARM EABI triple, `+mte`, dual C/C++ runs, `<stddef.h>`, and `<arm_acle.h>`. Risk/study note: this file is mostly about exact type-category checking on pointer-like builtins; qualifier propagation and “null or pointer” rules are the key semantic details.
