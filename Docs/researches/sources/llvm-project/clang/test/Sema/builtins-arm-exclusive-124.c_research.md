# Research: sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-124.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm-exclusive-124.c`
Purpose: ARM M-profile exclusive-access builtin availability test where 1/2/4-byte exclusives exist but 8-byte `ldrexd/strexd` do not. Functions `test_ldrex`, `test_strex`, `test_ldrexd`, and `test_strexd` validate accepted pointer widths and architecture-level rejection of 8-byte forms. Integration role: front-end target-feature gating for ARM exclusive memory builtins.
