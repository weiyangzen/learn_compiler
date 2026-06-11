# Research: sources/llvm-project/clang/test/CodeGen/microsoft-call-conv-x64.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/microsoft-call-conv-x64.c`
Purpose: shows that on Win64, `__fastcall` and `__stdcall` do not alter IR calling convention. Key symbols/config: functions `f1`/`f2`/`f4`/`f5`, function pointers, K&R-style `f7`, and plain `call void @...()` checks; integration role is x64 Microsoft calling-convention normalization coverage; study note is contrast with the 32-bit file is the important learning point.
