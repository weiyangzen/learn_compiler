# Research: sources/llvm-project/clang/test/AST/alignas_maybe_odr_cleanup.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/alignas_maybe_odr_cleanup.cpp`
- Purpose: AST-dump regression around `alignas` on a local variable using a class static constant, specifically checking the constant-expression node and its non-ODR-use cleanup behavior.
- Important symbols are `FOO::vec_align_bytes`, `FOO::foo()`, local `double a alignas(vec_align_bytes);`, and the precise `CHECK` lines expecting `non_odr_use_constant` in the dump. Integration role is AST correctness/serialization coverage; risk is incorrect ODR-use marking in constant-evaluated alignment expressions.
