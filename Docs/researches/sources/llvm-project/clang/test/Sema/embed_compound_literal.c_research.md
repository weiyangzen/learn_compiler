# Research: sources/llvm-project/clang/test/Sema/embed_compound_literal.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/embed_compound_literal.c`
Positive C23/C++ extension test for `#embed` used inside compound literals. `p1`, `p2`, and `p3` verify that embedded file bytes can initialize inferred and fixed-size arrays, including `limit(30)`. Integration role is source-level embed parsing in initializer contexts; ABI/tooling relevance is literal object layout from embedded binary data.
