# Research: sources/llvm-project/clang/test/Sema/ms-inline-asm-invalid-arch.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms-inline-asm-invalid-arch.c`
- Purpose: confirms MS-style inline asm is rejected on unsupported architectures.
- Key symbols: `__asm nop` under `powerpc64` with `-fasm-blocks`.
- Integration/risk/study: pure target-support gate for parser/Sema.
