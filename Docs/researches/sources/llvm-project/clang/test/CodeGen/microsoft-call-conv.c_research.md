# Research: sources/llvm-project/clang/test/CodeGen/microsoft-call-conv.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/microsoft-call-conv.c`
Purpose: 32-bit counterpart validating explicit x86 calling conventions. Key symbols/config: `__fastcall`, `__stdcall`, `__thiscall`, `__vectorcall`, function pointers, K&R `f7`, and variadic exceptions where some conventions drop back to default; integration role is IR calling-convention lowering coverage on i386; risk/study note is variadic fastcall/stdcall cannot preserve their special CC, which the checks document.
