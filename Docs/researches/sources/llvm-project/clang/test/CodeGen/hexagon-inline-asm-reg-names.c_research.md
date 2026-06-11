# Research: sources/llvm-project/clang/test/CodeGen/hexagon-inline-asm-reg-names.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-inline-asm-reg-names.c`
Purpose: exhaustive register-name acceptance test for Hexagon inline asm clobbers, including scalar, predicate, control, special, HVX vector, and grouped-register names. Each `test_*` function is a one-case probe; the checks verify the exact clobber string appears in emitted `asm sideeffect`. Dependencies are inline asm register-name parsing and target-specific register namespace mapping. Integration role is assembler-interface correctness; risk is renaming, rejecting, or mis-encoding valid user register names.
