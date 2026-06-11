# Research: sources/llvm-project/clang/test/Driver/output-file-cleanup.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/output-file-cleanup.c`
Crash/error cleanup regression test for output and dependency files. It uses `#pragma clang __debug crash`, missing includes, and invalid C to show when `-o` outputs and `-MF` dependency files should or should not survive, including multi-input partial-success cases; its integration role is with crash recovery and filesystem hygiene rather than codegen. Main risk is platform/filesystem variance, but the file clearly documents the intended cleanup matrix.
