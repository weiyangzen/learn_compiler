# Research: sources/llvm-project/clang/test/CodeGenCXX/union-tbaa2.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/union-tbaa2.cpp`
Purpose: verify TBAA metadata for stores through union members uses omnipotent-char-based aliasing rather than overly precise struct member tags. `A` writes AVX `__m256d` members `a` and `b` of a union that aliases `double c[8]`, and checks `tbaa !{!"omnipotent char", ...}`. Integration role is optimizer soundness for union aliasing.
