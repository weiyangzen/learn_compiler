# Research: sources/llvm-project/clang/test/AST/ast-dump-aarch64-mte.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-aarch64-mte.c`
Purpose: ensures ACLE Memory Tagging Extension wrappers lower to the expected AArch64 builtins in the AST. Dependencies are `-target-feature +mte`, `<stddef.h>`, and `<arm_acle.h>`; `test()` covers `__arm_mte_create_random_tag`, `increment_tag`, `exclude_tag`, `get_tag`, `set_tag`, and `ptrdiff`. Integration role is builtin header mapping and type conversion correctness; risk is tight coupling to builtin names/signatures like `__builtin_arm_irg` and `__builtin_arm_subp`.
