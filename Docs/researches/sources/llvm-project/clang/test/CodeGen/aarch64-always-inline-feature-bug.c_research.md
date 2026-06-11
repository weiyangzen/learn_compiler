# Research: sources/llvm-project/clang/test/CodeGen/aarch64-always-inline-feature-bug.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aarch64-always-inline-feature-bug.c`
- Purpose: reproducer for a bug where `always_inline` was wrongly rejected when unrelated target features were disabled on the command line.
- Important symbols/config: `foo` is `always_inline` and `target("neon")`; TU is compiled with `+neon +sve -sve`.
- Dependencies/integration: frontend attribute/feature resolution only; FileCheck just ensures `bar` is emitted, meaning the TU compiled and inlining eligibility was not rejected.
- Risks: narrow regression check; it does not verify the exact inline IR, only that feature interaction no longer hard-errors.
- Study notes: the key contract is per-function target features must be evaluated against features actually needed by that function, not unrelated disabled features.
