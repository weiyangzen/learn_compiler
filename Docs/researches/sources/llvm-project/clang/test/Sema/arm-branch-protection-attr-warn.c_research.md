# Research: sources/llvm-project/clang/test/Sema/arm-branch-protection-attr-warn.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-branch-protection-attr-warn.c`
Warning-focused branch-protection test on unsupported Thumbv6-M/cortex-m0 configurations. Each function shows that unsupported `branch-protection` in a `target` attribute causes the whole target attribute to be ignored with a warning. This complements the error-only parser coverage.
