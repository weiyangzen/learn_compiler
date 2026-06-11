# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/zvector2.c

Source group: `group-005721-49a823d6bc8f`
Grouped report: `Docs/researches/groups/group-005721-49a823d6bc8f_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zvector2.c`

This is a smaller SystemZ `z14` follow-on test focused on `vector float` lowering under optimization (`-O`). The `RUN` line emits optimized LLVM IR directly and checks it with `FileCheck`, so the test is validating that float-vector operations still lower predictably after optimization.

The key globals are `volatile vector float ff, ff2;` and `volatile vector bool int bi;`. The functions cover assignment, unary `+/-`, pre/post inc/dec, arithmetic and compound arithmetic, and float comparisons producing a bool-int mask vector. The checks confirm `fadd/fsub/fmul/fdiv/fneg` generation and `fcmp oeq/une/oge/ogt/ole/olt`, with comparison results sign-extended from `<4 x i1>` to `<4 x i32>` before storing into `bi`. Unlike `zvector.c`, this file also checks TBAA metadata presence and reuse on volatile accesses.

Its integration role is narrower: it regression-tests optimized CodeGen for `vector float` on a later SystemZ CPU target and validates metadata attachment alongside instruction selection. Risks are mostly around fragility of optimized IR and metadata numbering, though the file keeps scope tight enough to be manageable. Study notes: only float lanes are covered here, not double or integer vectors; ordered floating comparisons are used everywhere; and the bool result type for float comparisons is `vector bool int`, matching `<4 x i32>` masks rather than a float-typed vector.
