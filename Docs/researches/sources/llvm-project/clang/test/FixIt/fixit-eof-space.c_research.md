# Research: sources/llvm-project/clang/test/FixIt/fixit-eof-space.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-eof-space.c`
Purpose: tests fix-it emission at EOF without newline and with trailing space. Symbols/config: duplicate `extern`; binary/noeol file comment. Deps/integration: parseable-fixit renderer near file end. Risks/study: classic off-by-one and newline-normalization edge case.
