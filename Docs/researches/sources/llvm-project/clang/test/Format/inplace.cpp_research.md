# Research: sources/llvm-project/clang/test/Format/inplace.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/inplace.cpp`
Purpose: Windows regression for in-place formatting of large mapped files without leftover temp files. Symbols/config: giant file body, `RF*.TMP` negative check. Deps/integration: filesystem rewrite path. Risks/study: temporary-file cleanup under mapping pressure.
