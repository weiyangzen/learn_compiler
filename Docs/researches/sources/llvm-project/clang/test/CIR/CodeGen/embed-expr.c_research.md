# Research: sources/llvm-project/clang/test/CIR/CodeGen/embed-expr.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/embed-expr.c`
C23 `#embed` regression showing constant aggregate initialization via a private global copy when all elements are constant, and direct element stores when mixed with non-constant expressions. The visible embedded byte is `47` from `__FILE__`; the integration role is frontend-to-CIR expansion rather than backend ABI.
