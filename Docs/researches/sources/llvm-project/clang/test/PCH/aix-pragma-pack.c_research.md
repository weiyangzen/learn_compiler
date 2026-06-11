# Research: sources/llvm-project/clang/test/PCH/aix-pragma-pack.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/aix-pragma-pack.c`
Purpose: extensive AIX/XL `#pragma pack` / `#pragma align(natural)` round-trip test. Important configuration is the `HEADER` split plus mode macros `SET`, `RESET`, `PUSH`, `PUSH_POP`, `ALIGN_NATURAL`; checks verify warning text from `#pragma pack(show)` and record layout for `struct D`. Dependencies/integration: target-specific pragma state serialization, pack stack behavior, and AST/PCH consistency on 32- and 64-bit AIX. Risk/study note: pragma state is global compiler state, so update records must restore it exactly.
