# Research: sources/llvm-project/clang/test/CodeCompletion/incrememal-mode-completion-no-error.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/incrememal-mode-completion-no-error.cpp`
Checks that incremental-extensions mode can suppress noisy output for a syntactically incomplete top-level declaration (`void foo(`). The `wc -c` check expects zero bytes, so this is more about quiet failure mode than semantic completion.
