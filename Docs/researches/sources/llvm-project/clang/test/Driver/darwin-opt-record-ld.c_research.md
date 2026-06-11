# Research: sources/llvm-project/clang/test/Driver/darwin-opt-record-ld.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-opt-record-ld.c`
Purpose: verifies Darwin linker-plugin optimization remarks output naming and flags. Key config is `-fsave-optimization-record`, optional profile hotness/threshold, pass filters, output format/file, and multi-arch rejection of a single explicit file. Role: LTO remarks plumbing contract. Risk: output naming and fat-binary restrictions are easy to regress.
