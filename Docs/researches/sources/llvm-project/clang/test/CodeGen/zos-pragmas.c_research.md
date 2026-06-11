# Research: sources/llvm-project/clang/test/CodeGen/zos-pragmas.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/zos-pragmas.c`
z/OS pragma smoke test ensuring `#pragma export(a) export(b) export(c)` does not disturb ordinary global emission under hidden visibility. It is more about parser/semantic acceptance than visible IR differences.
