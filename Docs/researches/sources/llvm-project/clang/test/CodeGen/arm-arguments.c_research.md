# Research: sources/llvm-project/clang/test/CodeGen/arm-arguments.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-arguments.c`
Purpose: broad return/argument ABI regression test comparing ARM APCS-GNU and AAPCS for small structs, unions, empty members, complex types, aligned/byval structs, and Neon interactions. Important symbols/config: functions `f0`-`f35`, numerous small aggregate types, and checks for direct returns vs `sret`/`byval`; integration is frontend ABI lowering under two ARM ABIs. Risks/study notes: many cases encode historical bugs/PRs, so even seemingly redundant structs target specific classification edge cases.
