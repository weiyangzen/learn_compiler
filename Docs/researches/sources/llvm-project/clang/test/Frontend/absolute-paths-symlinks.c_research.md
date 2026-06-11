# Research: sources/llvm-project/clang/test/Frontend/absolute-paths-symlinks.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/absolute-paths-symlinks.c`
Purpose: verifies `-fdiagnostics-absolute-paths` resolves symlinked source filenames. Symbols/config: generated `link.c -> test.c`, invalid token text. Deps/integration: diagnostic path canonicalization. Risks/study: symlink resolution is platform-sensitive; unsupported on Windows.
