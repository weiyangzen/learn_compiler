# Research: sources/llvm-project/clang/test/CIR/CodeGen/call-no-decl.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/call-no-decl.c`
- Purpose: regression test for undeclared-function call typing in GNU89 mode.
- Important symbols/config: `bar` calls declared `foo` and undeclared `printf`; comments reference LLVM issue `#182175`.
- Dependencies/integration: CIR must synthesize `printf` as a variadic function so later calls with different arities remain verifier-safe.
- Risks/study notes: this is about frontend symbol/type recovery more than call lowering. The essential invariant is “no prior declaration => variadic CIR function type.”
