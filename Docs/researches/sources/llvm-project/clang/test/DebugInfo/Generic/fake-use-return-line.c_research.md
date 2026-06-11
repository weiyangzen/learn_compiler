# Research: sources/llvm-project/clang/test/DebugInfo/Generic/fake-use-return-line.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/fake-use-return-line.c`
Purpose: ensures `llvm.fake.use` introduced by extended variable liveness does not steal the return statement’s debug line. Key symbol is `main` and the checked return location after `llvm.fake.use`. Integration is return-line adjustment logic in epilogue generation; risk is any pass or codegen phase treating fake uses like real dominating stores.
