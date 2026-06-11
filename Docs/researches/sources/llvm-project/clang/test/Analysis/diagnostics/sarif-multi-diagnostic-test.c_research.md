# Research: sources/llvm-project/clang/test/Analysis/diagnostics/sarif-multi-diagnostic-test.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/sarif-multi-diagnostic-test.c`
SARIF/HTML output regression with mixed bug classes: taint, uninitialized function pointer call, divide-by-zero, leak, and Unicode identifiers/comments. It checks that multiple distinct results serialize stably and Unicode survives the pipeline.
