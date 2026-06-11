# Research: sources/llvm-project/clang/test/CodeGen/hexagon-brev-ld-ptr-incdec.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hexagon-brev-ld-ptr-incdec.c`
Purpose: Hexagon builtin regression ensuring pointer post-inc/dec arguments to `__builtin_brev_ld*` are evaluated once and typed correctly. Symbols are `brev_ptr_inc`, `brev_ptr_dec`, `brev_ptr_half`, `brev_ptr_byte`; checks watch `llvm.hexagon.L2.load*` intrinsics, pointer increments, and store widths. Dependencies are Hexagon builtin lowering, side-effect ordering, and integer-width-specific variants. Risk is double-evaluating `&*p1++` or storing with the wrong element width.
