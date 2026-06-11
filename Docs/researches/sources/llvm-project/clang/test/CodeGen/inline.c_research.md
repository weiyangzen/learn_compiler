# Research: sources/llvm-project/clang/test/CodeGen/inline.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline.c`
Purpose: large matrix test for C89/GNU89, C99, C++, and MS C inline linkage semantics. Important symbols are `ei`, `foo`, `bar`, `gnu_inline`, `gnu_ei_inline`, `test1`-`testC`, and `strlcpy`, with different `available_externally`, `linkonce_odr`, or full definitions expected per language mode. Dependencies are language standard flags, C++ mangling, and Win32 MS inline rules. Integration role: this is core linkage/ODR coverage for inline semantics in Clang CodeGen. Risk/study note: subtle differences between `inline`, `extern inline`, and `gnu_inline` are the point; do not generalize across modes.
