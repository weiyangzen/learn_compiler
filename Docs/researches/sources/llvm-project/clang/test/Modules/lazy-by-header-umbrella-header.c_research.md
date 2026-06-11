# Research: sources/llvm-project/clang/test/Modules/lazy-by-header-umbrella-header.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lazy-by-header-umbrella-header.c`
Purpose/role: checks conservative loading for modules declared with umbrella headers. Important symbols/configuration: `module A { umbrella header "A.h" }`, `A.h` includes `A_impl.h`, and TU includes `<A_impl.h>` directly; lazy mode should still load `A`. Dependencies/integration: contrasts umbrella-header coverage with an unrelated `module B`. Risks/study notes: lazy loader cannot know umbrella coverage without parsing the umbrella header, so conservative behavior is intentional.
