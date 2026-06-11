# Research: sources/llvm-project/clang/test/CodeGen/builtin-memfns.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-memfns.c`
C builtin-memory lowering test on `i386-pc-linux-gnu`, covering `__builtin_bzero/memset/memcpy/memmove`, checked fortified variants, `wmemcpy/wmemmove`, and plain libc `memcpy/memccpy`. The important behavior is IR selection and alignment inference: incomplete types fall back safely, packed fields must not overstate alignment, aligned globals preserve higher alignment, and some wide-char paths intentionally stay as library calls rather than `llvm.mem*`.
