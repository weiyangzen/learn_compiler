# Research: sources/llvm-project/clang/test/Modules/lazy-by-header-nested.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lazy-by-header-nested.c`
Purpose/role: ensures parent-directory module maps are found for nested header paths during lazy loading. Important symbols/configuration: module map declares `sub/A.h`, `sub/deep/B.h`, and unrelated `other/O.h`; TU includes the two nested headers and expects only `A` and `B` loads. Dependencies/integration: all paths are relative to one module map. Risks/study notes: tests path-prefix walking and relative-header matching logic.
