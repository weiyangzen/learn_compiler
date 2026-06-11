# Research: sources/llvm-project/clang/test/CIR/CodeGen/keep-persistent-storage-variables.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/keep-persistent-storage-variables.cpp`
- Purpose: checks `-fkeep-persistent-storage-variables` by forcing selected globals into `@llvm.compiler.used`.
- Important symbols: globals `g1`, `g2`, `g5`, `g6`, anonymous-namespace `s4`, `ST::s6`.
- Dependencies/integration: CIR emits an appending `llvm.compiler.used` array of `!cir.ptr<!void>` global views; LLVM uses metadata-section global array.
- Risks/study notes: this is retention/visibility plumbing, not runtime behavior. It is sensitive to mangled names and linkage classification.
