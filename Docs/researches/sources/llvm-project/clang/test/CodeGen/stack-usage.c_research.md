# Research: sources/llvm-project/clang/test/CodeGen/stack-usage.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-usage.c`
Purpose: checks `.su` stack-usage file generation, including source location reporting through an included file. `foo` has static stack use from `char a[8]`; included `bar` uses VLA-backed dynamic stack use. Risk is incorrect static/dynamic classification or bad file/line attribution.
