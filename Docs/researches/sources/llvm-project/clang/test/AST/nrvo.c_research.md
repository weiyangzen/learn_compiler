# Research: sources/llvm-project/clang/test/AST/nrvo.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/nrvo.c`
AST-dump test that C returns of local `struct A` objects are marked `nrvo`, including inside a block literal with `-fblocks`. Important symbols are `VarDecl ... nrvo`, the `ReturnStmt`, and the `LValueToRValue` cast on the returned variable; this is compiler-internal NRVO bookkeeping rather than codegen validation.
