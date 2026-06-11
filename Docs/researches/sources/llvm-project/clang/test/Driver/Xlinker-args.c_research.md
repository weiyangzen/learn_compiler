# Research: sources/llvm-project/clang/test/Driver/Xlinker-args.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/Xlinker-args.c`
Purpose: checks `-Xlinker` and `-Wl,` forwarding quirks across Darwin, MinGW, AIX, and Windows `link.exe`. Important case is Darwin intentionally dropping `--no-demangle` while preserving other arguments. Risk/study: platform-specific linker-driver normalization behavior is the core contract.
