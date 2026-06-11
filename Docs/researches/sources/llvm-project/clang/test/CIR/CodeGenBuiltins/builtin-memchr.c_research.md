# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-memchr.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-memchr.c`
- Purpose: ensures `__builtin_char_memchr` and generic `__builtin_memchr` lower to libc `memchr` calls.
- Important symbols: `test_char_memchr` uses constant pattern `123` and size `32`; CIR emits `cir.libc.memchr`, LLVM calls `@memchr`.
- Dependencies/integration/risk/study notes: this is a thin builtin-to-libcall bridge test; the main thing to watch is correct integer-width handling for the pattern and length parameters and pointer constness decay.
