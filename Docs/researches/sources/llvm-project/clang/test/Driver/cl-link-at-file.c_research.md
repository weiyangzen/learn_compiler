# Research: sources/llvm-project/clang/test/Driver/cl-link-at-file.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-link-at-file.c`
- Purpose: regression test for `/link` inside response files.
- Key coverage: `/link` must stop at the end of the response file and not absorb later `--` or positional inputs.
- Dependencies/integration: `%clang_cl -fuse-ld=link -### @file`.
- Risks/study notes: failure here tends to surface as misleading “argument unused” noise, so the test guards both parsing and user diagnostics.
