# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/musttail.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/musttail.c`
This is the central matrix for PPC `musttail`. `bar` tail-calls local `foo`; Linux is normally accepted, AIX always rejects `musttail`, and `+longcall` on PPC64LE makes the tail call impossible while `+pcrelative-memops` alone does not. The file integrates target features into semantic validation, and the main risk is feature interactions changing tail-call legality.
