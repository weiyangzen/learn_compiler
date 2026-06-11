# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-vcombine.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-vcombine.c`
- Purpose: verifies that `vcombine_*` intrinsics are lowered as pure vector concatenations.
- Configuration: `+neon`, `mem2reg`, Linux AArch64 triple.
- Important symbols: `test_vcombine_*` across signed, unsigned, polynomial, and floating types; every check expects a single `shufflevector` concatenating `low` and `high`.
- Dependencies: `<arm_neon.h>` only; no special ISA extensions beyond baseline NEON.
- Integration role: serves as a canonical “wrapper should become a shuffle” test and documents type coverage for combine operations.
- Risks: low semantic risk, but still sensitive to unexpected canonicalization away from the exact shuffle form.
- Study notes: this is a good reference file for understanding Clang’s preferred IR shape for simple lane-preserving vector assembly.
