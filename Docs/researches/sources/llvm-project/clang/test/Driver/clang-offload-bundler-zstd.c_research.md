# Research: sources/llvm-project/clang/test/Driver/clang-offload-bundler-zstd.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/clang-offload-bundler-zstd.c`
- Purpose: zstd-backed analogue of the zlib offload bundle tests.
- Key coverage: default compressed format v3, verbose size/hash reporting, `-compression-level`, `-bundle-align`, archive unbundling, and no host bundle in `-list`.
- Dependencies/integration: requires zstd, `diff`, `llvm-ar`, `clang-offload-bundler`.
- Risks/study notes: this pins zstd as the selected compression backend when available and fixes its reported metadata format.
