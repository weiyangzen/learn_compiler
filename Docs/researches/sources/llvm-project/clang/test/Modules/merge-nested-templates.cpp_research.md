# Research: sources/llvm-project/clang/test/Modules/merge-nested-templates.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-nested-templates.cpp`
Purpose/role: regression test for nested template merging across modular headers. Important symbols/configuration: includes `c.h` and expects no diagnostics. Dependencies/integration: `%S/Inputs/merge-nested-templates`. Risks/study notes: minimal driver; the interesting work is in imported template definitions.
