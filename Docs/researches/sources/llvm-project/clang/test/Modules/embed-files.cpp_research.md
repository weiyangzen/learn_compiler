# Research: sources/llvm-project/clang/test/Modules/embed-files.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/embed-files.cpp`
Purpose: tests that embedded-file PCMs can still satisfy imports after source headers are removed, and that differing declarations from embedded headers still diagnose properly. Role: embedded-source robustness regression. Risk: unsupported on Windows due to delete semantics.
