# Research: sources/llvm-project/clang/test/Modules/embed-files-compressed.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/embed-files-compressed.cpp`
Purpose: checks that `-fmodules-embed-all-files` compresses highly repetitive embedded file contents effectively. Role: artifact-size regression for embedded-file PCM containers. Risk: depends on zlib/zstd availability and file-size threshold.
