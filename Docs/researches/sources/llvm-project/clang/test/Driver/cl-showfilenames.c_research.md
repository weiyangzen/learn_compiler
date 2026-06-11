# Research: sources/llvm-project/clang/test/Driver/cl-showfilenames.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-showfilenames.c`
- Purpose: covers `/showFilenames` output during actual compilation.
- Key coverage: file basenames are printed before diagnostics, multiple inputs print multiple names, and `/showFilenames-` disables the feature.
- Dependencies/integration: uses `#pragma message "Hello"` and `-fno-integrated-cc1`.
- Risks/study notes: ordering of filename vs warning output matters because build tooling may parse it.
