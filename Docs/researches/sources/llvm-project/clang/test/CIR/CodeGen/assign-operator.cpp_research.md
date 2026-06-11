# Research: sources/llvm-project/clang/test/CIR/CodeGen/assign-operator.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/assign-operator.cpp`
- Purpose: covers ordinary overloaded assignment, assignment expression result semantics, implicit copy assignment generation, trivial-member memcpy selection, and operand evaluation order.
- Key symbols: `x::operator=(int)`, `f(int,int)`, structs `A/B/C`, generated `C::operator=`, `copy_c`, structs `D/E`, `copy_ref_to_ref`.
- Configuration: Android AArch64 C++11 target; compares CIR, CIR-to-LLVM, and classic LLVM.
- Integration role: validates multiple assignment lowering paths: explicit member operator calls, builtin compound assignment, synthesized special members, and sequencing of RHS-before-LHS for reference-returning expressions.
- Risks/study notes: the `C` case is the most ABI-relevant: non-trivially-copyable `B` still uses bulk copy for the array member because assignment is trivial/defaulted there; `copy_ref_to_ref` guards against evaluation-order regressions.
