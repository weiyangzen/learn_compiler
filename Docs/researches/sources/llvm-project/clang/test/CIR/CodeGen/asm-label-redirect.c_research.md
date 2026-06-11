# Research: sources/llvm-project/clang/test/CIR/CodeGen/asm-label-redirect.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/asm-label-redirect.c`
- Purpose: simulates GNU `__REDIRECT_NTH` with two declarations mapping to the same asm symbol but different pointee types.
- Key symbols: `my_stat`, `real_impl`, structs `my_stat` / `my_stat64`, `test`.
- Configuration: raw codegen with LLVM passes disabled to keep call shapes visible.
- Integration role: shows CIR collapsing both declarations to one symbol, using a direct call when operand types match the stored signature and an indirect bitcast call when they do not.
- Risks/study notes: first-seen declaration order determines the stored CIR function type; downstream behavior therefore depends on materialization order, which is exactly what this regression guards.
