# Research: sources/llvm-project/clang/test/CodeGen/constantexpr-fneg.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/constantexpr-fneg.c`
- Purpose: regression for bitcode writing when a simplify-able floating negation constant expression appears in a compound expression.
- Important symbols/configuration: `main` returns `-(*c = &b != a);`; run pipeline emits bitcode then disassembles it.
- Dependencies/integration/risk/study notes: key point is preserving valid IR/bitcode for `fneg` generated from a boolean-to-float path; this is more about serializer robustness than language semantics.
