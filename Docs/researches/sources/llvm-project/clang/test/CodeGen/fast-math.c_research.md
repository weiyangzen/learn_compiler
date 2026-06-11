# Research: sources/llvm-project/clang/test/CodeGen/fast-math.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fast-math.c`
Purpose: smoke test that `-ffast-math -ffp-contract=fast` marks FP ops with `fast`. Globals `f0/f1/f2` and `foo` are simple anchors; study note is this is flag-to-IR FMF propagation.
