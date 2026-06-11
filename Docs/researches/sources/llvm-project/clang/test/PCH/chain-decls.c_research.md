# Research: sources/llvm-project/clang/test/PCH/chain-decls.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-decls.c`
Purpose: C-side consumer of the `chain-decls` headers, plus AST-print validation. Important symbols are calls to `f/g/one/two/many/noret` and uses of `struct one/two/three/many`. Dependencies/integration: chained declaration completion, attribute updates, and AST printer output. Risk/study note: `noret()` call in `int h(void)` also incidentally exercises noreturn behavior.
