# Research: sources/llvm-project/clang/test/Frontend/fwarn-stack-size.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/fwarn-stack-size.c`
Purpose: checks that `-fwarn-stack-size=42` is preserved as an LLVM function attribute. The only integration point is frontend emission of `"warn-stack-size"="42"` on `foo`.
