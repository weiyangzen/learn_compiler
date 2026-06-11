# Research: sources/llvm-project/clang/test/CodeGenCXX/ext-int.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ext-int.cpp`

- Purpose: broad `_BitInt` CodeGen suite covering struct layout, bitfields, arrays, mangling, RTTI/typeid, varargs, casts, `offsetof`, shifts, vectors, TBAA, zero-init, and large template instantiations.
- Important symbols/config: record layout structs (`BitFields*`, `HasBitInt*`, `S`), `_BitInt`/vector mangling helpers, `TakesVarargs`, `typeid_tests`, `Shift*`, `VectorTest`, `TBAATest`, and namespace `gh189643`.
- Dependencies/integration: spans layout lowering, ABI classification, LLVM scalar/vector integer support, RTTI symbol naming, varargs ABI handling, metadata (`!tbaa`), and template mangling.
- Risks/study notes: one of the richest `_BitInt` references here. Separate concerns carefully: layout/ABI rules, mangling rules, and TBAA rules are independent axes.
