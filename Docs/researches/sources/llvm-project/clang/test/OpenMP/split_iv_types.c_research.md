# Research: sources/llvm-project/clang/test/OpenMP/split_iv_types.c

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_iv_types.c`
Codegen coverage for non-`int` induction variable types under `split`. `unsigned_iv` checks unsigned comparison lowering (`icmp ult i32`), while `long_iv` checks signed 64-bit comparisons (`icmp slt i64`), both using `.split.iv`. Dependencies are canonical loop typing and split IV arithmetic across signedness/width. Risk is type truncation or choosing signed comparisons for unsigned loops.
