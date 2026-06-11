# Research: sources/llvm-project/clang/test/CodeGen/builtin-counted-by-ref.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-counted-by-ref.c`
Purpose: tests `__builtin_counted_by_ref` for flexible array members and pointer members annotated with `counted_by(...)`. `test1`, `test2`, `test4`, and `test5` verify the builtin resolves to the controlling count field, even through nested anonymous aggregates or inner named structs; `test3` shows generic code can detect unsupported cases and ignore the builtin result. Integration role: supports safer allocation/init patterns for counted flexible members. Risk/study note: offset computation to the count field is the core behavior, and `test5` specifically guards lexical-context resolution for nested named structs.
