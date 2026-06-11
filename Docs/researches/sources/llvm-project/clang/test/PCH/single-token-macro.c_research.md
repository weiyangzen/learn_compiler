# Research: sources/llvm-project/clang/test/PCH/single-token-macro.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/single-token-macro.c`
Purpose: regression for macros whose replacement list is a single token, specifically `__stdcall` after local undef/redef. `STDCALL` aliases `__stdcall`, declares `Foo`, and the use phase defines it; success shows macro tokens and calling-convention spelling survive PCH. Risk is token-preservation bugs for special predefined-like identifiers.
