# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-inline.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-inline.c`
- Purpose: tests interaction between builtin recognition and user-provided `extern inline`/`gnu_inline` definitions for libc-like functions.
- Important symbols: inline `memcpy` should synthesize a private internal `memcpy.inline` helper; later shadowing with a full `memmove` definition should suppress any `.inline` clone and call the real function instead.
- Dependencies/integration/risk/study notes: integration point is symbol management around builtin declarations vs user definitions; the file documents a current CIR-vs-OGCG difference for `test_shadowed_memmove` because CIR has not yet implemented `nobuiltin` handling.
