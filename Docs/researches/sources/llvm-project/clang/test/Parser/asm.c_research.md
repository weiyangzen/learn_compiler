# Research: sources/llvm-project/clang/test/Parser/asm.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/asm.c`
Purpose: baseline GNU asm parser regression file with empty clobber lists, invalid string literals, attribute application to asm statements, top-level asm syntax, and unterminated string recovery. It also checks that `__has_extension(gnu_asm)` is enabled by default. Risk is parser crashes on malformed asm forms.
