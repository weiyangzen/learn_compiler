# Research: sources/llvm-project/clang/test/CIR/CodeGen/asm-label-inline-builtins.c

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/asm-label-inline-builtins.c`
- Purpose: ensures asm-renamed inline builtins keep a consistent generated `*.inline` symbol name at both definition and call sites.
- Key symbols: asm-labeled `vprintf`, `__vfprintf_chk`, `__vprintf_chk`, inline wrapper `vprintf(...)`, and `test(...)`.
- Configuration: disables LLVM passes to preserve raw naming and compares CIR, CIR-to-LLVM, and classic LLVM.
- Integration role: validates name formation for inline wrappers when declarations use GNU `__asm` labels, a pattern common in libc headers.
- Risks/study notes: symbol identity is the core risk; the callee must be emitted as `@__vprintfieee128.inline` and the caller must reference exactly that symbol rather than the source spelling.
