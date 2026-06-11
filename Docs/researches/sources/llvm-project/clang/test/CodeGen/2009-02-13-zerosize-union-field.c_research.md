# Research: sources/llvm-project/clang/test/CodeGen/2009-02-13-zerosize-union-field.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-02-13-zerosize-union-field.c`
Purpose: checks size/alignment of unions with zero-width aligned fields on i686 Darwin. Important typedefs are `a` and `b`, runtime `printf` of `sizeof`/`__alignof__`; integration is zero-sized field ABI layout.
