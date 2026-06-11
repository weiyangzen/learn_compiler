# Research: sources/llvm-project/clang/test/Modules/no-check-relocated-fw-private.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-check-relocated-fw-private.c`
Purpose/role: companion to the previous test, but private headers are exposed as separate framework module `FW2_Private`. Important symbols/configuration: same framework layout except private map declares `framework module FW2_Private`; importing `<FW2/FW2_Private.h>` should remark `importing module 'FW2_Private'`. Dependencies/integration: relocation checks disabled again. Risks/study notes: distinguishes two legitimate private-framework modeling styles.
