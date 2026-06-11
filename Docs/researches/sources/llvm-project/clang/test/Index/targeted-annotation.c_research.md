# Research: sources/llvm-project/clang/test/Index/targeted-annotation.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-annotation.c`
Purpose: targeted token-annotation regression test for local code, included headers, and selected deserialized declarations from a PCH. Key local symbols are `LocalVar1`/`LocalVar2`; the `RUN` matrix annotates this file, `targeted-fields.h`, `targeted-nested1.h`, and `targeted-top.h` while using `-Xclang -error-on-deserialized-decl=...` to prove only the requested slice is touched. Dependencies are visible targeted headers plus a PCH built from `targeted-top.h`; study note: this is about lazy deserialization boundaries and editing-mode parity.
