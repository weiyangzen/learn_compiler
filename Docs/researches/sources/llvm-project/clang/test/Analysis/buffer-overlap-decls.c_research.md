# Research: sources/llvm-project/clang/test/Analysis/buffer-overlap-decls.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/buffer-overlap-decls.c`
Purpose: no-crash defensive test when the BufferOverlap checker sees incompatible proxy declarations of known libc functions. Key symbols/config: fake `memcpy`, `strcpy`, `strxfrm` taking `int` parameters, incompatible-library-redeclaration warning suppressed. Integration role: ensures signature-based modeling fails safely. Risk/study note: pure robustness coverage.
