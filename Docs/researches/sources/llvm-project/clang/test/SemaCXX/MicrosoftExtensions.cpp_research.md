# Research: sources/llvm-project/clang/test/SemaCXX/MicrosoftExtensions.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftExtensions.cpp`
Large test of `-fms-extensions` and related compatibility behavior: anonymous union/struct type declarations, `__stdcall`, `__unaligned`, fixed-underlying-type enums pre-C++11, `dllimport`/`dllexport`, pointer-to-int casts, `__declspec(property)`, `sealed`/`abstract`, and union references. It is one of the major policy files for Microsoft-specific parsing and diagnostics, so wording and mode/version gating are the main risks.
