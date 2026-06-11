# Research: sources/llvm-project/clang/test/Sema/implicit-ms-builtin-decl.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/implicit-ms-builtin-decl.c`
Purpose: analogous to the Intel file, but for MS builtins/intrinsics under `-fms-extensions`. Important symbols/config: `_byteswap_*`, `__mulh`, `__umulh`, x86_64 vs i386 splits, and a deliberate incompatible redeclaration for `_byteswap_ulong`; integration role is target/platform-specific builtin declaration coverage; risk/study note: 32-bit mode intentionally falls back to ordinary undeclared-function errors for some names.
