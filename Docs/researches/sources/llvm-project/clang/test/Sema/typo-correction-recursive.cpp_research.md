# Research: sources/llvm-project/clang/test/Sema/typo-correction-recursive.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/typo-correction-recursive.cpp`
- Purpose: tests recursive typo-correction behavior across member-call chains, including when some typos are fixable and others are ambiguous.
- Important symbols/configuration: `DeepClass`, `Y`, `Z`, `Scope`, `Ambiguous*`, `DeepAmbiguityHelper`, and `Dog` scenarios.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: good study file for typo-correction stopping rules: Clang should not fabricate deep corrections when earlier lookup steps are unresolved or ambiguous.
