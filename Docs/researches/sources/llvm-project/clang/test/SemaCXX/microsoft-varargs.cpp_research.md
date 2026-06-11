# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-varargs.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-varargs.cpp`
- `Purpose / integration`: Positive semantic test for Windows/MS varargs handling and the builtin `__builtin_va_*` path.
- `Key points`: `test___va_start` manually expands the ABI arithmetic around `va_list`; `builtin` uses standard builtins; `test___va_start_ignore_const` ensures const/volatile casts in the canonical expansion are tolerated. This is ABI-facing frontend support.
