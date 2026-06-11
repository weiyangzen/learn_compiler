# Research: sources/llvm-project/clang/test/OpenMP/split_pch_codegen.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_pch_codegen.cpp`
PCH round-trip coverage for split in AST dump/print and host IR. `foo(int n)` with `counts(3, omp_fill)` is compiled normally and via `-emit-pch`/`-include-pch`, and both AST/IR paths must still show the directive and `.split.iv`. Dependencies are AST serialization/deserialization and split codegen stability post-PCH. Risk is lost clause payload or changed lowered structure after deserialization.
