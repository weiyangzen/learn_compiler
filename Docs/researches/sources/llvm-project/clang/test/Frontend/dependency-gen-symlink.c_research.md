# Research: sources/llvm-project/clang/test/Frontend/dependency-gen-symlink.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/dependency-gen-symlink.c`
Purpose: ensures depfiles preserve both original and symlinked include paths while excluding system headers. Symbols/config: `a/header.h`, symlink `b/header.h`, system `with-header-guard.h`. Deps/integration: include tracking and canonicalization policy. Risks/study: symlink dedup must not erase distinct textual dependencies.
