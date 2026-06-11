# Research: sources/llvm-project/clang/test/CodeGen/ext-int.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ext-int.c`
Purpose: wide functional test for `_BitInt` layout, VLAs, `_Generic`, `offsetof`, size-1 integers, large-width structs, varargs, pointer arithmetic, globals, and bit-fields. Important symbols include `GlobSize1`, `GenericTest`, `VLATest`, `Size1*`, and conditional large-width functions like `foo`, `bar`, `foobar`, `bitField`; risks center on storage layout/alignment and correct trunc/sext/zext around non-power-of-two widths.
