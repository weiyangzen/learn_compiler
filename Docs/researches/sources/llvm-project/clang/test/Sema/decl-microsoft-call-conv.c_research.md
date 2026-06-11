# Research: sources/llvm-project/clang/test/Sema/decl-microsoft-call-conv.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/decl-microsoft-call-conv.c`
Targeted Windows i686 C-mode test for Microsoft calling conventions on prototyped vs old-style declarations. The `CrcGenerateTable*` functions cover `__fastcall`, `__stdcall`, `__thiscall`, `__pascal`, and `__vectorcall`; it depends on target triple `i686-pc-win32` and validates that no-prototype declarations/definitions are rejected or warned per convention. ABI relevance is high because these conventions affect mangling/call lowering; study note: `.c` mode matters because empty parameter lists mean “no prototype”, not `void`.
