# Research: sources/llvm-project/clang/test/Modules/codegen-visibility.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/codegen-visibility.cpp`
Purpose: verifies explicit modules built under default visibility can be consumed under hidden visibility without wrong linkage. Key symbols: `f1`..`f4`; checks IR for `declare`, `internal`, `weak_odr`. Role: codegen/linkage regression across module visibility modes. Risk: target-specific (`arm64e`) and IR-shape sensitive.
