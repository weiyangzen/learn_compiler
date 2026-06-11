# Research: sources/llvm-project/clang/test/ClangScanDeps/static-analyzer.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/static-analyzer.c`
Ensures dependency scanning respects static-analyzer predefined state enough that `__clang_analyzer__`-guarded includes are visible. The file is compiled via separate clang and clang-cl inputs from a shared CDB, and both should list `analyze_header_input.h`; this matters for analyzer-mode correctness in dependency extraction.
