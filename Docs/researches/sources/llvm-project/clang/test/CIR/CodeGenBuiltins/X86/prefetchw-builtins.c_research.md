# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/prefetchw-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/prefetchw-builtins.c`
- Purpose: verifies `_m_prefetchw` and `_m_prefetch` lowering to CIR prefetch ops and `llvm.prefetch`.
- Key symbols/config: includes `<x86intrin.h>`; RUN lines use `+sse`. `_m_prefetchw` checks write prefetch with locality 3; `_m_prefetch` checks read prefetch with locality 3.
- Integration/risk/study notes: the file is small but useful because it pins the mapping from x86 builtin spelling to generic prefetch parameters `(rw, locality, cache type)`. Any reversal of read/write encoding would be obvious here.
