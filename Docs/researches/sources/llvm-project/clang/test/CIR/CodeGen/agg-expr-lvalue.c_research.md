# Research: sources/llvm-project/clang/test/CIR/CodeGen/agg-expr-lvalue.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/agg-expr-lvalue.c`
Purpose: tests CIR aggregate-expression lvalue handling for member access, arrow access, dereference, and string-array initialization. Symbols/config: `Point`, `Line`, `cir.copy`, global constant aggregates, `llvm.memcpy`. Deps/integration: `AggExprEmitter` behavior mirrored across CIR and LLVM. Risks/study notes: confirms these expressions are treated as copyable aggregate lvalues, not scalarized piecemeal.
