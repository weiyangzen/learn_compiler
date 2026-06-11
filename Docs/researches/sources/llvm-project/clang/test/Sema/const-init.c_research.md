# Research: sources/llvm-project/clang/test/Sema/const-init.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/const-init.c`
Purpose: checks C23 `constexpr` initialization semantics for infinities and division-by-zero. It distinguishes ordinary `const` from `constexpr`.
Important symbols/config: `inf1`, `inf2`, `inf3`; `inf2` must fail because `1.0/0.0` is not permitted in a constexpr initializer. Integration role: targeted regression for new C23 constant-initialization rules. Risks/study notes: compact but high-signal for constexpr diagnostics and note emission.
