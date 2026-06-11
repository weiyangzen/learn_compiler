# Research: sources/llvm-project/clang/test/Sema/attr-target-unsupported.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-unsupported.c`
Purpose: verifies Clang rejects target multiversioning on unsupported backends (`mips-linux-gnu`). Symbols `foo` and `bar` exercise both multi-version pairs and lone `default` declarations. Integration role: guards target capability checks before FMV machinery proceeds; risk: regression here would incorrectly enable partial FMV semantics on unsupported architectures.
