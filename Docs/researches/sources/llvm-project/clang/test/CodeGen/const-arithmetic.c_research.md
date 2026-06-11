# Research: sources/llvm-project/clang/test/CodeGen/const-arithmetic.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/const-arithmetic.c`
- Purpose: verifies constant pointer arithmetic folding for global initializers involving negative struct-array offsets.
- Important symbols/configuration: extern `g0[]` with element type `{ unsigned char a, b; }`; globals `g1`, `g2` use `g0 + -1` and `g0 - 23`; checks canonical `getelementptr (i8, ptr @g0, i64 -2/-46)`.
- Dependencies/integration/risk/study notes: highlights that constant folding operates in bytes after element-size scaling; useful for studying how typed pointer arithmetic becomes byte GEPs in LLVM IR.
