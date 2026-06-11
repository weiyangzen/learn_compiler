# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vlnu8.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vlnu8.c`
Purpose: overloaded unsigned 8-bit load coverage for `__riscv_nds_vlnu8_*`, lowering to `llvm.riscv.nds.vlnu*`. The structure is identical to the signed overloaded load test, covering all LMULs and `_tu/_tum/_tumu/_mu` policies under `+xandesvsintload`. Important symbols are unsigned vector result types, overloaded API names, and the unsigned intrinsic opcode `vlnu`. Integration role: completes overloaded signed/unsigned load coverage for the Andes extension headers and Clang lowering path. Risks/study notes: as with the non-overloaded unsigned version, unsignedness is expressed by API/intrinsic name rather than LLVM IR element type, so naming-table regressions are the main concern.
