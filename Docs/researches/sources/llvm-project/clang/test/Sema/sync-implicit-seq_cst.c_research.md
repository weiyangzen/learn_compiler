# Research: sources/llvm-project/clang/test/Sema/sync-implicit-seq_cst.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/sync-implicit-seq_cst.c`
- Purpose: verifies `-Watomic-implicit-seq-cst` warns on legacy `__sync_*` builtins that imply sequential consistency.
- Important symbols/configuration: each wrapper function isolates one builtin: fetch/add-family, CAS, fence, and lock primitives.
- Dependencies/integration: freestanding C11 on i686 Linux; exercises builtin classification rather than library headers.
- Risks/study notes: diagnostics are policy-driven, not semantic errors; this file encodes the exact set of builtins Clang treats as implicit seq_cst.
