# Research: sources/llvm-project/clang/test/CodeGen/function-min-vector-width.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/function-min-vector-width.c`
Purpose: verifies lowering of `__min_vector_width__` to LLVM’s `"min-legal-vector-width"` attribute. The only symbol is `foo`, annotated with `128`. Dependencies are attribute parsing and IR emission on x86_64. Integration role is backend feature-control correctness for vector legalization.
