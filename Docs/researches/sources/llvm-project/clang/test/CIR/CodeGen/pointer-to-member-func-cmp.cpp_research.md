# Research: sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-member-func-cmp.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-member-func-cmp.cpp`
Purpose: verifies PMF equality/inequality semantics after lowering to the two-word representation. Important symbols are `cmp_eq`/`cmp_ne`, field extraction from the anonymous PMF record, null tests, and the target-specific x86 vs AArch64 logic for virtual-tag handling. Integration role: comparison semantics here are ABI-sensitive, so this test guards the lowered CIR and LLVM logic, not just surface syntax. Risks/study notes: null PMFs are not a simple pairwise compare on AArch64; the test explicitly encodes the extra tag-bit conditions.
