# Research: sources/llvm-project/clang/test/Headers/ms-wchar.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/ms-wchar.c`
- Purpose: C-mode check for `_WCHAR_T_DEFINED` behavior after including `<stddef.h>` in MS compatibility mode.
- Notes: It asserts `_WCHAR_T_DEFINED` becomes set while `_NATIVE_WCHAR_T_DEFINED` does not; this is header macro contract coverage.
