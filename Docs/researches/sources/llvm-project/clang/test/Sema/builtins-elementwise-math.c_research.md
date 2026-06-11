# Research: sources/llvm-project/clang/test/Sema/builtins-elementwise-math.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-elementwise-math.c`
Purpose: exhaustive Sema coverage for the generic `__builtin_elementwise_*` family across integer, floating, vector, enum, `_BitInt`, address-space-qualified, and const-qualified operands. Important symbols are the vector typedefs (`float4`, `int3`, etc.) and a long set of per-builtin test functions covering arity, exact-type matching, category restrictions, deprecated aliases (`max`/`min`), vector lane-count compatibility, and return-type preservation. Dependencies/config: C99 on x86_64 Darwin, ext-vector types, and `-pedantic -verify`. Risk/study note: the file is effectively a semantic spec for these builtins; the most important pattern is that Clang usually requires identical operand types rather than usual arithmetic conversions.
