# Research: sources/llvm-project/clang/test/PCH/struct.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/struct.c`
Purpose: consumer for `struct.h` covering record fields, anonymous unions, forward declarations, nested structs, and bit-field restrictions. It accesses `Point::x`, conditional union members through `fun`, forward-declared `Fun2`, and intentionally errors on taking the address of bit-field `fun->is_ptr`. Risk is record layout/member lookup discrepancies after PCH load.
