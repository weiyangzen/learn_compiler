# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_priority_messages.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_priority_messages.cpp`
- Purpose: Sema test for `priority(...)` clause parsing and semantic validation on `taskloop simd`.
- Important coverage: malformed syntax, duplicate `priority`, non-value references, extra tokens, and non-negative integer requirement.
- Key symbols: templated `tmain` plus `main` repeat dependent/non-dependent cases; `foobool` and ternaries show accepted scalar expressions.
- Dependencies: OpenMP parser/Sema only.
- Integration role: Pins the legality of task priority metadata on `taskloop simd` without involving runtime lowering.
- Risks/study notes: Very targeted and mostly parser-oriented; because `priority(0)` is allowed while `-1` is not, this file documents the non-negative rule precisely.
