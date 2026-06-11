# Research: sources/llvm-project/clang/test/Preprocessor/embed_ext_compat_diags.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/embed_ext_compat_diags.c`
Purpose: tests extension/compatibility diagnostics for `#embed` across C23, pre-C23 C, and C++. Important symbols/configuration: `-pedantic`, `-Wpre-c23-compat`, `-x c++`, guarded by `__has_embed("jk.txt")`. Dependencies: language-mode diagnostic gating. Integration role: keeps new directive surfaced as extension only where appropriate. Risks: warning group names and wording are policy-sensitive. Study notes: one actual `#embed` line carries all expected warning variants.
