# Research: sources/llvm-project/clang/test/Sema/MicrosoftExtensions.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/MicrosoftExtensions.c`
Purpose: large C regression suite for Microsoft extensions. Key areas are flexible arrays in otherwise-illegal places, anonymous structs/unions and promoted fields, fixed-underlying-type enums, `uuid` rejection in C, deprecated declspecs, pointer attributes (`__sptr`, `__uptr`, `__ptr32`, `__ptr64`, `__unaligned`), and XL-style varargs helpers. Role: exercises parser, type system, attribute merging, and warning quality across a broad MS surface; study note: promoted-member access (`var.a`, `var.b`) is the semantic centerpiece.
