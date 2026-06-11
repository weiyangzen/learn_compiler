# Research: sources/llvm-project/clang/test/CodeGen/lanai-arguments.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/lanai-arguments.c`
Purpose: verifies Lanai ABI lowering for scalar, struct, union, enum, bitfield, and sret cases. Important functions `f0`-`f10` check `inreg` passing, coercions, and sret returns for small aggregates. Dependency is Lanai target-specific ABI lowering. Integration role: backend ABI contract coverage for a niche target. Risk: enums use underlying type width, unions/bitfields are coerced, and return strategy changes with aggregate shape.
