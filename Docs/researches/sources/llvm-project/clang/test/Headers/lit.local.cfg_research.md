# Research: sources/llvm-project/clang/test/Headers/lit.local.cfg

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/lit.local.cfg`
- Purpose: Local lit configuration that adds a `%clang_src_sema_dir` substitution.
- Notes: Integration role is test-driver plumbing: it exposes `clang/lib/Sema` paths to tests that need TableGen or source-directory access.
