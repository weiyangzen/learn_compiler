# Research: sources/llvm-project/clang/test/Modules/diag-pragma-nonaffecting.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/diag-pragma-nonaffecting.cpp`
Purpose: regression where explicit-module pragma diagnostic mappings were corrupted by non-affecting module maps. Key symbols: `suppressed`, `unsuppressed`. Role: ensures per-module pragma state is preserved and applied during template instantiation. Risk: warning suppression versus non-suppression is the observable.
