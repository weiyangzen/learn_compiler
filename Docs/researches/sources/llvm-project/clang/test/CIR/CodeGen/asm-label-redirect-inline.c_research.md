# Research: sources/llvm-project/clang/test/CIR/CodeGen/asm-label-redirect-inline.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/asm-label-redirect-inline.c`
- Purpose: regression test for asm-redirected declarations whose later inline definition has a different prototype.
- Key symbols: `struct my_stat`, `struct my_stat64`, `xreal_impl`, inline `real_impl`, asm-redirected `my_stat`, and `test`.
- Configuration: disables LLVM passes and heavily documents CIR’s lazy `FuncOp` materialization plus later signature replacement.
- Integration role: ensures pre-existing direct calls are rewritten into indirect bitcasted calls when the canonical function signature changes after inline body emission.
- Risks/study notes: this is a subtle type-rewrite hazard. The CIR check is stricter than LLVM output because LLVM IR can still show a plain call after later normalization, while CIR must explicitly survive the prototype mismatch at rewrite time.
