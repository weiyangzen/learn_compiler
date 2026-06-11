# Research: sources/llvm-project/clang/test/Headers/ms-no-wchar.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/ms-no-wchar.cpp`
- Purpose: Confirms MSVC mode with `-fno-wchar` still makes `wchar_t` available through headers as a typedef rather than builtin type.
- Notes: Minimal but important for `/Zc:wchar_t-` compatibility.
