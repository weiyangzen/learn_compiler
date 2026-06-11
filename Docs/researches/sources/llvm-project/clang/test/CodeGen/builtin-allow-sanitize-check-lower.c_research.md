# Research: sources/llvm-project/clang/test/CodeGen/builtin-allow-sanitize-check-lower.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-allow-sanitize-check-lower.c`
Purpose: verifies the higher-level builtin `__builtin_allow_sanitize_check("address")` constant-folds after inlining based on function sanitizer state. `check()` is always_inline; `test_sanitize` should return `true`, while `test_no_sanitize` should return `false`, with no remaining `llvm.allow.sanitize.address` call. Integration role: covers post-inlining simplification of sanitize-check queries. Risk/study note: this is not the raw intrinsic-emission test; it is the lowered/folded behavior.
