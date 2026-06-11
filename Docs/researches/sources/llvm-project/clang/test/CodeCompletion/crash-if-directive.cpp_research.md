# Research: sources/llvm-project/clang/test/CodeCompletion/crash-if-directive.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/crash-if-directive.cpp`
Preprocessor recovery test for completion inside malformed macro-expanded `#if`/`#elif` directives. One location should complete successfully; another intentionally fails, so the study value is robustness around incomplete directive expressions.
