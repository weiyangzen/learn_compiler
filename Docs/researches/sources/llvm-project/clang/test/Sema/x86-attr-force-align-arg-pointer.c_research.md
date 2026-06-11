# Research: sources/llvm-project/clang/test/Sema/x86-attr-force-align-arg-pointer.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/x86-attr-force-align-arg-pointer.c`
Checks placement and applicability of `force_align_arg_pointer` on i386 Darwin. It exercises valid function declarations/definitions and ignored uses on function pointer types / typedefs, while warning on a variable; risk is mostly attribute-subject matching and declaration-merging behavior.
