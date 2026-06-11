# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-error.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-ppc-xlcompat-error.c`
Purpose: large negative suite for XL-compatible PPC builtins. Important coverage includes trap builtins `__tw`/`__tdw`, rotate-and-mask builtins, FPSCR controls `__mtfs*`, `__rdlam`, `__alignx`, many 64-bit-only builtins under `#ifndef __PPC64__`, and `__mfspr`/`__mtspr`. Role: validates constantness, valid ranges, bitmask shape requirements, and target-width restrictions.
