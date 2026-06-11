# Research: sources/llvm-project/clang/test/Misc/pragma-attribute-strict-subjects.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/pragma-attribute-strict-subjects.c`
- Purpose/integration: validates subject-matcher contradiction detection and strict-subject enforcement for `#pragma clang attribute`, especially with `abi_tag`.
- Risks/study notes: this file documents matcher semantics (`any`, negation, redundancy) and recovery after pragma errors.
