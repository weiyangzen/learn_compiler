# Research: sources/llvm-project/clang/test/CIR/CodeGen/compound_literal.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/compound_literal.cpp`
- Purpose: checks compound literal codegen for scalar, complex, vector, and struct cases.
- Important symbols/config: scalar/complex literals allocate `.compoundliteral` temporaries; struct literal `(Point){5,10}` is emitted as a private constant plus `cir.copy`; vector literal uses `#cir.const_vector`.
- Dependencies: C compound literal semantics, vector extensions via `__attribute__((vector_size(16)))`, and `llvm.memcpy` for aggregate copies.
- Integration role: distinguishes when CIR materializes a temporary alloca versus when it can lower to a constant global plus copy.
- Risks: OGCG divergence for vectors is explicitly called out as a FIXME/oversight, so this area is intentionally unstable.
- Study notes: the struct case is the best example of CIR preferring a constant global aggregate and copy, while scalar/complex cases still materialize locals.
