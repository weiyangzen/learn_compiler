# Research: sources/llvm-project/clang/test/Analysis/string.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/string.c`
- Purpose: comprehensive CStringChecker test suite covering length, copy, concatenation, comparison, tokenization, memory clearing, overflow, overlap, nullability, non-null-terminated inputs, symbolic lengths, builtins/variants, and many known precision gaps.
- Important config/symbols: multiple run lines toggle builtins, fortified variants, taint, and specialized subcheckers. Key families include `strlen/strnlen`, `strcpy/stpcpy/strcat/strncpy/strncat`, `strcmp/strncmp/strcasecmp/strncasecmp`, `strsep`, `memset/bzero/explicit_bzero`, and `strxfrm`.
- Dependencies/integration: integrates core symbolic execution, `unix.cstring`, `alpha.unix.cstring`, `unix.Malloc`, taint, object-size builtins, and buffer-region reasoning. Many tests depend on preserved metadata facts like symbolic string lengths before and after modeled calls.
- Risks/study notes: this file doubles as a bug ledger. `FIXME` sections document current weaknesses around metadata liveness, embedded NUL handling, union/partial-region memset precision, symbolic byte values, and some destination-size reasoning. It is the densest source here for checker behavior and known limitations.
