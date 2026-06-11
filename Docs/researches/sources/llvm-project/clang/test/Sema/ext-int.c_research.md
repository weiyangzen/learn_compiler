# Research: sources/llvm-project/clang/test/Sema/ext-int.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/ext-int.c`
C `_BitInt` type-system test under `-Wimplicit-int-conversion`. `EI31`, `Ternary`, `CursedBitField`, `EXPR_HAS_TYPE`, `Ops`, and `FromPaper*` verify ternary common types, forbidden oversized bit-fields, unary promotion behavior, and arithmetic conversion rules from the C2x paper examples. ABI/tooling relevance is strong because `_BitInt` widths affect layout and conversion semantics.
