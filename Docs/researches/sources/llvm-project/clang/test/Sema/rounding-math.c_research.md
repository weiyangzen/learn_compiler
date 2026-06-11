# Research: sources/llvm-project/clang/test/Sema/rounding-math.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/rounding-math.c`
Constant-folding behavior test with and without `-frounding-math`. It uses `_Static_assert`, typedef sizes, enum values, bitfields, and VLA/negative-size distinctions to show when `1.0/3.0` expressions are folded and when warnings differ. Integration role is semantic constant-evaluation policy under non-default FP environment assumptions.
