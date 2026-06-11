# Research: sources/llvm-project/clang/test/CodeGen/mingw-long-double.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mingw-long-double.c`
Purpose: compares long-double representation and ABI across MinGW32, MinGW64, and MSVC64. Key symbols/config: aggregate layout, scalar/complex long double globals, `TestLD`, `TestLDC`, varargs extraction, and helper calls `__mulxc3` vs `__muldc3`; integration role is target ABI/type-model coverage for one of the most divergent scalar types; risk/study note is Win64 MSVC treats `long double` as `double`, while GNU targets keep `x86_fp80`.
