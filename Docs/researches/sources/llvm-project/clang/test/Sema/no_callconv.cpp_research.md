# Research: sources/llvm-project/clang/test/Sema/no_callconv.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/no_callconv.cpp`
- Purpose: validates target support for many calling conventions, especially PS4 rejections versus generic acceptance/warnings elsewhere.
- Key symbols: `__vectorcall`, `__regcall`, `ms_abi`, `swiftcall`, `preserve_*`, `stdcall`, `fastcall`, `thiscall`, plus conflicting `funcR`.
- Integration/risk/study: combines target gating with redeclaration compatibility; good map of which conventions are hard errors versus ignored/unsupported warnings.
