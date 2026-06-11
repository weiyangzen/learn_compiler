# Research: sources/llvm-project/clang/test/Driver/output-file-is-dir.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/output-file-is-dir.c`
Minimal guard that `-o` pointing at a directory is rejected without clobbering the directory. Integration role is basic driver/fs validation, and the study note is that even trivial tests matter because bad output-path handling can become destructive.
