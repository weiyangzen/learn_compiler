# Research: sources/llvm-project/clang/test/Driver/fat-archive-unbundle-ext.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/fat-archive-unbundle-ext.c`
Purpose: checks offload fat archive unbundling preserves original member file extension when extracting device archives and emits no warnings. Dependencies: `clang-offload-bundler`, `llvm-ar`. Role: offload archive tooling contract. Risk: archive member renaming/extensions can break downstream tooling.
