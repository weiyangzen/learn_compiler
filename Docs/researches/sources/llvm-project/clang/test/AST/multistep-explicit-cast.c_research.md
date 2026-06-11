# Research: sources/llvm-project/clang/test/AST/multistep-explicit-cast.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/multistep-explicit-cast.c`
C AST-dump regression for distinguishing ordinary implicit conversions from implicit nodes inserted inside explicit C casts. The important contract is that plain `return x;` emits `ImplicitCastExpr` nodes without `part_of_explicit_cast`, while `(unsigned char)x` / `(signed char)x` mark only the inserted `LValueToRValue` under `CStyleCastExpr`; serialization through PCH is also covered, so this guards AST persistence as well as initial construction.
