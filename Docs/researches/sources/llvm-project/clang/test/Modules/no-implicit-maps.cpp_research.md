# Research: sources/llvm-project/clang/test/Modules/no-implicit-maps.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-implicit-maps.cpp`
Purpose/role: ensures `@import` does not discover modules unless implicit module maps are enabled or explicit maps are given. Important symbols/configuration: `@import libPrivate1;` expects `not found`. Dependencies/integration: `%S/Inputs/private` is on the include path but no `-fimplicit-module-maps` is used. Risks/study notes: simple negative test for discovery policy.
