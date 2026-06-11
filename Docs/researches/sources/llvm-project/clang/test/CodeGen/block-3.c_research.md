# Research: sources/llvm-project/clang/test/CodeGen/block-3.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/block-3.c`
Purpose: sanity checks blocks codegen for a GNU statement-expression inside a `__block` variable initializer and for empty-struct parameters in block types (`PR13229`). Symbols of interest are the anonymous block in `main`, empty `struct Z`, block typedef `B`, and block invocation `b1(z1)`. Integration role: protects less-common AST forms from crashing or mislowering when nested inside block captures/signatures. Risk/study note: the file is more about “should compile” than precise IR shape.
