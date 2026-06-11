# Research: sources/llvm-project/clang/test/CodeGen/arm-aapcs-zerolength-bitfield.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-aapcs-zerolength-bitfield.c`
Purpose: layout conformance test for zero-length bitfields under AAPCS on ARM, using compile-time `offsetof`/`sizeof` assertions across many structure patterns. Important symbols/config: structs `t1`-`t21` and negative-size-array assertions; integration is target layout logic in Sema/AST rather than emitted IR. Risks/study notes: zero-length bitfields strongly influence alignment and padding; these cases encode the AAPCS rulebook in executable form.
