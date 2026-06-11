# Research: sources/llvm-project/clang/test/CodeGen/finite-math.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/finite-math.c`
Purpose: checks individual fast-math-like flags (`-menable-no-infs`, `-menable-no-nans`, `-fno-signed-zeros`, `-freciprocal-math`, `-mreassociate`) map to the expected per-op FMF. `foo` on globals `f0/f1/f2` is the sole probe.
